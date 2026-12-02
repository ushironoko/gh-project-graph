<script setup lang="ts">
import { computed, ref, useId, watch } from "vue";
import { safeHref } from "../ui/labels.ts";
import ProjectForm from "./ProjectForm.vue";
import SymbolIcon from "./SymbolIcon.vue";

const {
  title,
  url,
  refText,
  sidebarOpen,
  sidebarBeside,
  zoom,
  matchCount,
  matchIndex,
  inputError,
} = defineProps<{
  title: string;
  url: string;
  refText: string;
  sidebarOpen: boolean;
  sidebarBeside: boolean;
  zoom: number;
  matchCount: number | null;
  matchIndex: number | null;
  inputError: string | null;
}>();

const emit = defineEmits<{
  submit: [];
  showSidebar: [];
  zoomBy: [factor: number];
  fit: [];
  nextMatch: [direction: number];
}>();

const input = defineModel<string>("input", { required: true });
const query = defineModel<string>("query", { required: true });

const popoverId = useId();
const titleButton = ref<HTMLButtonElement | null>(null);
const popover = ref<HTMLElement | null>(null);
const form = ref<InstanceType<typeof ProjectForm> | null>(null);
const search = ref<HTMLInputElement | null>(null);

const zoomLabel = computed(() => `${Math.round(zoom * 100)}%`);

const matchLabel = computed(() => {
  if (matchCount === null) return "";
  if (matchCount === 0) return "一致なし";
  return matchIndex === null ? `${matchCount} 件` : `${matchIndex + 1} / ${matchCount}`;
});

const POPOVER_MARGIN = 12;

const onBeforeToggle = (e: Event) => {
  if (!(e instanceof ToggleEvent) || e.newState !== "open") return;
  const r = titleButton.value?.getBoundingClientRect();
  const el = popover.value;
  if (!r || !el) return;
  const width = Math.min(360, window.innerWidth - 2 * POPOVER_MARGIN);
  const left = Math.min(r.left, window.innerWidth - width - POPOVER_MARGIN);
  el.style.width = `${width}px`;
  el.style.left = `${Math.round(Math.max(POPOVER_MARGIN, left))}px`;
  el.style.top = `${Math.round(r.bottom + 8)}px`;
};

watch(
  () => [sidebarOpen, sidebarBeside],
  () => {
    if (popover.value?.matches(":popover-open")) popover.value.hidePopover();
  },
);

const onToggle = (e: Event) => {
  if (e instanceof ToggleEvent && e.newState === "open") form.value?.focus();
};

const clearSearch = () => {
  query.value = "";
  search.value?.focus();
};

const onSearchEscape = (e: KeyboardEvent) => {
  if (!query.value) return;
  e.preventDefault();
  e.stopPropagation();
  clearSearch();
};

defineExpose({ focusSearch: () => search.value?.select() });
</script>

<template>
  <header class="toolbar" :class="{ 'beside-sidebar': sidebarBeside }">
    <div class="leading">
      <button
        v-if="!sidebarOpen"
        type="button"
        aria-label="サイドバーを表示"
        class="capsule glass icon-only"
        title="サイドバーを表示（⌃⌘S）"
        @click="emit('showSidebar')"
      >
        <SymbolIcon name="sidebar" />
      </button>
      <button
        ref="titleButton"
        type="button"
        aria-haspopup="dialog"
        class="title"
        :popovertarget="popoverId"
        title="Project を切り替える"
      >
        <span class="title-text">
          <span class="name">{{ title }}</span>
          <span class="sub">{{ refText }}</span>
        </span>
        <SymbolIcon name="chevronDown" :size="14" />
      </button>
    </div>

    <div class="trailing">
      <div aria-label="表示倍率" class="capsule glass zoom" role="group">
        <button type="button" aria-label="縮小" title="縮小（−）" @click="emit('zoomBy', 0.8)">
          <SymbolIcon name="minus" />
        </button>
        <span class="zoom-value">{{ zoomLabel }}</span>
        <button type="button" aria-label="拡大" title="拡大（+）" @click="emit('zoomBy', 1.25)">
          <SymbolIcon name="plus" />
        </button>
        <span aria-hidden="true" class="divider" />
        <button type="button" aria-label="全体を表示" title="全体を表示（F）" @click="emit('fit')">
          <SymbolIcon name="fit" />
        </button>
      </div>

      <form class="capsule glass search" role="search" @submit.prevent="emit('nextMatch', 1)">
        <SymbolIcon class="lens" name="search" :size="14" />
        <input
          ref="search"
          v-model="query"
          aria-label="タイトルか #番号で検索"
          placeholder="検索"
          type="search"
          @keydown.esc="onSearchEscape"
          @keydown.shift.enter.prevent="emit('nextMatch', -1)"
        />
        <template v-if="query">
          <span aria-live="polite" class="match">{{ matchLabel }}</span>
          <button
            type="button"
            aria-label="前の一致"
            title="前の一致（⇧Enter）"
            :disabled="!matchCount"
            @click="emit('nextMatch', -1)"
            @keydown.esc="onSearchEscape"
          >
            <SymbolIcon name="chevronUp" :size="14" />
          </button>
          <button
            type="button"
            aria-label="次の一致"
            title="次の一致（Enter）"
            :disabled="!matchCount"
            @click="emit('nextMatch', 1)"
            @keydown.esc="onSearchEscape"
          >
            <SymbolIcon name="chevronDown" :size="14" />
          </button>
          <button
            type="button"
            aria-label="検索を消去"
            class="clear"
            @click="clearSearch"
            @keydown.esc="onSearchEscape"
          >
            <svg aria-hidden="true" height="14" viewBox="0 0 16 16" width="14">
              <circle cx="8" cy="8" r="7" />
              <path d="M5.75 5.75l4.5 4.5M10.25 5.75l-4.5 4.5" />
            </svg>
          </button>
        </template>
      </form>
    </div>

    <div
      :id="popoverId"
      ref="popover"
      aria-label="Project"
      class="popover glass"
      popover="auto"
      role="dialog"
      @beforetoggle="onBeforeToggle"
      @toggle="onToggle"
    >
      <div class="pop-head">
        <p class="pop-title">{{ title }}</p>
        <a
          v-if="safeHref(url)"
          class="pop-link"
          :href="safeHref(url)"
          rel="noopener noreferrer"
          target="_blank"
        >GitHub で開く<SymbolIcon name="arrowUpRight" :size="14" /></a>
      </div>
      <p class="pop-label">別の Project を開く</p>
      <ProjectForm ref="form" v-model="input" :error="inputError" @submit="emit('submit')" />
    </div>
  </header>
</template>

<style scoped>
.toolbar {
  position: absolute;
  top: calc(var(--gap) + var(--inset));
  left: calc(var(--gap) + var(--inset));
  right: calc(var(--gap) + var(--inset));
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  height: var(--control-height);
  pointer-events: none;
  z-index: 30;
  transition: left var(--enter) var(--ease);
}
.toolbar.beside-sidebar {
  left: calc(var(--gap) * 2 + var(--sidebar-width));
}
.toolbar > * {
  pointer-events: auto;
}
.leading,
.trailing {
  display: flex;
  align-items: center;
  gap: 8px;
  min-width: 0;
}
.leading {
  flex: 1 1 auto;
}
.trailing {
  flex: 0 1 auto;
}
.capsule {
  display: flex;
  align-items: center;
  height: var(--control-height);
  border-radius: calc(var(--control-height) / 2);
}
button {
  border: 0;
  background: none;
  color: var(--label);
  cursor: pointer;
}
.icon-only {
  justify-content: center;
  width: var(--control-height);
  flex: none;
  color: var(--label-2);
}
.icon-only:hover {
  color: var(--label);
}
.title {
  display: flex;
  align-items: center;
  gap: 6px;
  min-width: 0;
  height: var(--control-height);
  padding: 0 10px 0 12px;
  border-radius: calc(var(--control-height) / 2);
  color: var(--label-2);
  text-align: left;
  transition: background-color var(--fast) var(--ease);
}
.title:hover,
.title:focus-visible {
  background: var(--fill);
}
.title-text {
  display: grid;
  min-width: 0;
}
.name {
  overflow: hidden;
  color: var(--label);
  font-size: 13px;
  font-weight: 700;
  line-height: 16px;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.sub {
  overflow: hidden;
  font-size: 11px;
  line-height: 14px;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.zoom {
  gap: 2px;
  padding: 0 4px;
}
.zoom button,
.search button {
  display: grid;
  place-items: center;
  width: 28px;
  height: 28px;
  border-radius: 14px;
  color: var(--label-2);
  transition:
    background-color var(--fast) var(--ease),
    color var(--fast) var(--ease);
}
.zoom button:hover,
.search button:hover:not(:disabled) {
  background: var(--fill);
  color: var(--label);
}
.search button:disabled {
  opacity: 0.4;
  cursor: default;
}
.zoom-value {
  min-width: 40px;
  color: var(--label-2);
  font-size: 12px;
  text-align: center;
}
.divider {
  width: 1px;
  height: 16px;
  margin: 0 2px;
  background: var(--separator-strong);
}
.search {
  gap: 2px;
  width: 260px;
  min-width: 160px;
  padding: 0 4px 0 12px;
  flex: 0 1 260px;
}
.lens {
  color: var(--label-2);
}
.search input {
  flex: 1;
  min-width: 0;
  height: 28px;
  padding: 0 4px 0 6px;
  border: 0;
  background: none;
  outline: none;
}
.search input::-webkit-search-cancel-button {
  appearance: none;
}
.search:focus-within {
  box-shadow:
    inset 0 1px 0 var(--glass-highlight),
    0 0 0 2px var(--accent),
    var(--glass-shadow);
}
.match {
  flex: none;
  padding: 0 4px;
  color: var(--label-2);
  font-size: 11px;
  white-space: nowrap;
}
.clear svg circle {
  fill: var(--label-3);
}
.clear svg path {
  fill: none;
  stroke: var(--card);
  stroke-width: 1.6;
  stroke-linecap: round;
}
.popover {
  position: fixed;
  inset: auto;
  margin: 0;
  width: 360px;
  padding: 14px;
  border: 0;
  border-radius: 16px;
  color: var(--label);
}
.popover:popover-open {
  display: grid;
  gap: 12px;
  animation: pop var(--fast) var(--ease);
}
@keyframes pop {
  from {
    opacity: 0;
    transform: translateY(-4px) scale(0.98);
  }
}
@keyframes appear {
  from {
    opacity: 0;
  }
}
.pop-head {
  display: grid;
  gap: 4px;
  padding-bottom: 12px;
  border-bottom: 1px solid var(--separator);
}
.pop-title {
  margin: 0;
  font-size: 15px;
  font-weight: 600;
  line-height: 20px;
  overflow-wrap: anywhere;
}
.pop-link {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  justify-self: start;
  color: var(--accent);
  font-size: 12px;
  text-decoration: none;
}
.pop-link:hover {
  text-decoration: underline;
}
.pop-label {
  margin: 0 0 -4px;
  color: var(--label-2);
  font-size: 11px;
  font-weight: 600;
  line-height: 14px;
}
@media (max-width: 720px) {
  .search {
    width: auto;
    min-width: 120px;
  }
  .zoom-value {
    display: none;
  }
}
@media (prefers-reduced-motion: reduce) {
  .popover:popover-open {
    animation-name: appear;
  }
}
</style>
