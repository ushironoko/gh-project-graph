<script setup lang="ts">
import { computed, onBeforeUnmount, onMounted, reactive, ref, shallowRef, watch } from "vue";
import { createClient } from "./client/api.ts";
import AppSidebar from "./components/AppSidebar.vue";
import AppToolbar from "./components/AppToolbar.vue";
import GraphPlane from "./components/GraphPlane.vue";
import WelcomeView from "./components/WelcomeView.vue";
import { useDetails } from "./composables/useDetails.ts";
import { useProject } from "./composables/useProject.ts";
import { chooseTimeScale, layoutGraph } from "./layout/layout.ts";
import { filterGraph } from "./model/filter.ts";
import { formatProjectRef, parseProjectRef } from "./model/projectRef.ts";
import { edgeKinds, type EdgeKind, type GraphNode } from "./model/types.ts";
import { CARD, CHROME, WIDE_WINDOW_QUERY } from "./ui/dimensions.ts";

const STORAGE_KEY = "gh-project-graph:last";

const storage = {
  get: () => {
    try {
      return localStorage.getItem(STORAGE_KEY);
    } catch {
      return null;
    }
  },
  set: (value: string) => {
    try {
      localStorage.setItem(STORAGE_KEY, value);
    } catch {
      return;
    }
  },
};

const request = createClient({ endpoint: "/api/graphql", fetch: (url, init) => fetch(url, init) });
const project = useProject(request);
const details = useDetails(request);

const input = ref("");
const query = ref("");
const filters = reactive({ showClosed: true, showExternal: true, hideIsolated: false });
const kinds = shallowRef<ReadonlySet<EdgeKind>>(new Set(edgeKinds));
const pxPerDay = ref(40);
const inputError = ref<string | null>(null);
const plane = ref<InstanceType<typeof GraphPlane> | null>(null);
const toolbar = ref<InstanceType<typeof AppToolbar> | null>(null);

const sidebarOpen = ref(true);
const isWide = ref(true);
let wide: MediaQueryList | null = null;
const onWideChange = (e: MediaQueryListEvent) => {
  isWide.value = e.matches;
  sidebarOpen.value = e.matches;
};

const sidebarBeside = computed(() => sidebarOpen.value && isWide.value);

const chromeVars = {
  "--gap": `${CHROME.gap}px`,
  "--inset": `${CHROME.inset}px`,
  "--control-height": `${CHROME.controlHeight}px`,
  "--sidebar-width": `${CHROME.sidebarWidth}px`,
};

const ready = computed(() => (project.state.value.status === "ready" ? project.state.value : null));

const insets = computed(() => ({
  top: CHROME.gap * 2 + CHROME.inset + CHROME.controlHeight,
  axis: CHROME.axisHeight,
  left: sidebarBeside.value ? CHROME.gap + CHROME.sidebarWidth : 0,
}));

const submit = () => {
  const parsed = parseProjectRef(input.value);
  if (!parsed) {
    inputError.value =
      "Project の URL（https://github.com/orgs/OWNER/projects/N）か OWNER/N の形式で入力してください";
    return;
  }
  inputError.value = null;
  const short = formatProjectRef(parsed);
  input.value = short;
  storage.set(short);
  const url = new URL(window.location.href);
  url.searchParams.set("project", short);
  window.history.replaceState(null, "", url);
  details.clear();
  void project.load(parsed);
};

const formError = computed(
  () =>
    inputError.value ??
    (project.state.value.status === "error"
      ? `読み込めませんでした。URL とトークンの権限を確認してください（${project.state.value.message}）`
      : null),
);

const toggleKind = (kind: EdgeKind) => {
  const next = new Set(kinds.value);
  if (next.has(kind)) next.delete(kind);
  else next.add(kind);
  kinds.value = next;
};

const visible = computed(() =>
  project.graph.value
    ? filterGraph(project.graph.value, { ...filters, kinds: kinds.value })
    : { nodes: [], edges: [] },
);

const kindCounts = computed(() => {
  const counts = Object.fromEntries(edgeKinds.map((k) => [k, 0])) as Record<EdgeKind, number>;
  project.graph.value?.edges.forEach((e) => {
    counts[e.kind] += 1;
  });
  return counts;
});

const layout = computed(() =>
  layoutGraph(visible.value.nodes, visible.value.edges, { ...CARD, pxPerDay: pxPerDay.value }),
);

const fitKey = computed(() => ready.value?.loadedAt ?? 0);

watch(project.graph, (graph) => {
  if (!graph) return;
  const width = Math.max(200, window.innerWidth - insets.value.left);
  const height = Math.max(200, window.innerHeight - insets.value.top - insets.value.axis);
  pxPerDay.value = chooseTimeScale(visible.value.nodes, visible.value.edges, CARD, width / height);
});

watch(
  () => project.state.value.status === "ready" && filters,
  () => plane.value?.fit(),
  { deep: true, flush: "post" },
);

const tryExample = () => {
  input.value = "github/4247";
  submit();
};

const loadDetail = (node: GraphNode, force: boolean) => {
  void details.load(node, force);
};

const onKey = (e: KeyboardEvent) => {
  if (!ready.value) return;
  const key = e.key.toLowerCase();
  if (e.metaKey && e.ctrlKey && key === "s") {
    e.preventDefault();
    sidebarOpen.value = !sidebarOpen.value;
  } else if ((e.metaKey || e.ctrlKey) && !e.altKey && !e.shiftKey && key === "f") {
    e.preventDefault();
    toolbar.value?.focusSearch();
  }
};

onMounted(() => {
  const fromUrl = new URLSearchParams(window.location.search).get("project");
  input.value = fromUrl ?? storage.get() ?? "";
  if (fromUrl && parseProjectRef(fromUrl)) submit();
  wide = window.matchMedia(WIDE_WINDOW_QUERY);
  isWide.value = wide.matches;
  sidebarOpen.value = wide.matches;
  wide.addEventListener("change", onWideChange);
  window.addEventListener("keydown", onKey);
});

onBeforeUnmount(() => {
  wide?.removeEventListener("change", onWideChange);
  window.removeEventListener("keydown", onKey);
});
</script>

<template>
  <div class="window" :style="chromeVars">
    <template v-if="ready">
      <AppToolbar
        ref="toolbar"
        v-model:input="input"
        v-model:query="query"
        :title="ready.title"
        :url="ready.url"
        :ref-text="formatProjectRef(ready.ref)"
        :sidebar-open="sidebarOpen"
        :sidebar-beside="sidebarBeside"
        :zoom="plane?.zoom ?? 1"
        :match-count="plane?.matchCount ?? null"
        :match-index="plane?.matchIndex ?? null"
        :input-error="inputError"
        @fit="plane?.fit()"
        @next-match="(d) => plane?.focusNextMatch(d)"
        @show-sidebar="sidebarOpen = true"
        @submit="submit"
        @zoom-by="(f) => plane?.zoomBy(f)"
      />
      <AppSidebar
        v-if="sidebarOpen"
        v-model:hide-isolated="filters.hideIsolated"
        v-model:px-per-day="pxPerDay"
        v-model:show-closed="filters.showClosed"
        v-model:show-external="filters.showExternal"
        :visible="visible"
        :kinds="kinds"
        :kind-counts="kindCounts"
        @hide="sidebarOpen = false"
        @toggle-kind="toggleKind"
      />
      <GraphPlane
        ref="plane"
        :nodes="visible.nodes"
        :edges="visible.edges"
        :layout="layout"
        :px-per-day="pxPerDay"
        :query="query"
        :entries="details.entries"
        :fit-key="fitKey"
        :insets="insets"
        @load-detail="loadDetail"
      />
    </template>

    <WelcomeView
      v-else
      v-model:input="input"
      :error="formError"
      :state="project.state.value"
      @example="tryExample"
      @submit="submit"
    />
  </div>
</template>

<style scoped>
.window {
  position: relative;
  height: 100%;
  overflow: hidden;
}
</style>
