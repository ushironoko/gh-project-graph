<script setup lang="ts">
import { computed } from "vue";
import type { ProjectState } from "../composables/useProject.ts";
import ProjectForm from "./ProjectForm.vue";
import SymbolIcon from "./SymbolIcon.vue";

const { state, error } = defineProps<{ state: ProjectState; error: string | null }>();

const emit = defineEmits<{ submit: []; example: [] }>();

const input = defineModel<string>("input", { required: true });

const progress = computed(() =>
  state.status === "loading" && state.total > 0 ? state.loaded / state.total : null,
);

const previewCards = [
  { n: 1182, x: 24, y: 56, state: "done", w: 96, w2: 64 },
  { n: 1190, x: 208, y: 56, state: "open", w: 88, w2: 72 },
  { n: 2417, x: 24, y: 168, state: "done", w: 104, w2: 56 },
  { n: 2431, x: 208, y: 168, state: "open", w: 80, w2: 96 },
  { n: 2438, x: 304, y: 248, state: "open", w: 72, w2: 48 },
] as const;

const legend = [
  { kind: "blocks", label: "ブロック" },
  { kind: "closes", label: "クローズ" },
  { kind: "base", label: "ベースブランチ" },
  { kind: "parent", label: "サブIssue" },
] as const;
</script>

<template>
  <main class="welcome">
    <section v-if="state.status === 'loading'" aria-live="polite" class="loading">
      <p class="loading-title">アイテムを取得中</p>
      <div
        aria-label="取得の進み具合"
        class="meter"
        role="progressbar"
        :aria-valuemax="state.total || undefined"
        :aria-valuenow="state.total ? state.loaded : undefined"
      >
        <span
          :class="{ indeterminate: progress === null }"
          :style="progress === null ? undefined : { transform: `scaleX(${progress})` }"
        />
      </div>
      <p class="loading-count">
        {{ state.total ? `${state.loaded} / ${state.total} 件` : "Project を確認しています" }}
      </p>
    </section>

    <div v-else class="intro">
      <div class="copy">
        <span aria-hidden="true" class="tile"><SymbolIcon name="graph" :size="28" /></span>
        <h1 class="title">Issue と PR の依存を、<wbr />作られた順に並べて辿る</h1>
        <p class="lead">
          GitHub Project を読み込むと、ブロック・サブIssue・スタックPRなどの関係を線にして、作成日時の横軸に並べます。
        </p>
        <ProjectForm v-model="input" :error="error" size="large" @submit="emit('submit')" />
        <button type="button" class="example" @click="emit('example')">
          例として github/4247 を開く
        </button>
        <ul class="hints">
          <li><span class="keys"><kbd>ドラッグ</kbd>/<kbd>矢印キー</kbd></span>平面を移動</li>
          <li><span class="keys"><kbd>⌘</kbd>+<kbd>スクロール</kbd></span>拡大・縮小</li>
          <li><span class="keys"><kbd>F</kbd></span>全体を表示</li>
          <li><span class="keys"><kbd>クリック</kbd></span>カードの詳細をその場で開く</li>
        </ul>
      </div>

      <figure aria-hidden="true" class="preview">
        <svg height="320" viewBox="0 0 448 320" width="448">
          <g class="p-axis">
            <line
              v-for="x in [24, 136, 248, 360]"
              :key="x"
              class="p-tick"
              :x1="x"
              :x2="x"
              y1="28"
              y2="320"
            />
            <text
              v-for="(t, i) in ['3/2', '3/9', '3/16', '3/23']"
              :key="t"
              :x="[24, 136, 248, 360][i]! + 6"
              y="18"
            >{{ t }}</text>
            <line class="p-now" x1="424" x2="424" y1="28" y2="320" />
            <rect class="p-now-pill" height="18" rx="9" width="36" x="406" y="5" />
            <text class="p-now-text" text-anchor="middle" x="424" y="18">今日</text>
          </g>
          <path class="p-edge blocks" d="M152 84 C180 84 180 84 208 84" />
          <path class="p-edge closes" d="M88 168 C88 144 88 136 88 112" />
          <path class="p-edge base" d="M152 196 C180 196 180 196 208 196" />
          <path class="p-edge parent" d="M272 224 C272 240 368 232 368 248" />
          <g
            v-for="c in previewCards"
            :key="c.n"
            class="p-card"
            :transform="`translate(${c.x} ${c.y})`"
          >
            <line class="p-pin" x1="0" x2="0" y1="-10" y2="0" />
            <circle class="p-pin-dot" cx="0" cy="-10" r="2" />
            <path
              class="p-face"
              d="M0 0h116a12 12 0 0 1 12 12v32a12 12 0 0 1-12 12H12A12 12 0 0 1 0 44Z"
            />
            <circle :class="`p-state ${c.state}`" cx="16" cy="16" r="5" />
            <text class="p-num" x="28" y="20">#{{ c.n }}</text>
            <rect class="p-line" x="12" y="30" :width="c.w" height="6" rx="3" />
            <rect class="p-line" x="12" y="42" :width="c.w2" height="6" rx="3" />
          </g>
        </svg>
        <figcaption>
          <span v-for="l in legend" :key="l.kind"><i :class="l.kind" />{{ l.label }}</span>
        </figcaption>
      </figure>
    </div>
  </main>
</template>

<style scoped>
.welcome {
  position: absolute;
  inset: 0;
  display: grid;
  place-items: center;
  padding: 48px 32px;
  overflow: auto;
  background-color: var(--plane);
  background-image: radial-gradient(circle at 1px 1px, var(--dot) 1px, transparent 1.2px);
  background-size: 24px 24px;
}
.intro {
  display: grid;
  grid-template-columns: minmax(0, 440px) minmax(0, 448px);
  gap: 64px;
  align-items: center;
  max-width: 1000px;
}
.copy {
  display: grid;
  gap: 20px;
  justify-items: start;
}
.tile {
  display: grid;
  place-items: center;
  width: 56px;
  height: 56px;
  border-radius: 14px;
  background: linear-gradient(180deg, var(--card), color-mix(in srgb, var(--card) 88%, var(--accent)));
  box-shadow:
    0 0 0 1px var(--separator),
    0 6px 16px var(--shadow-float);
  color: var(--accent);
}
.title {
  margin: 0;
  font-size: 26px;
  font-weight: 600;
  line-height: 34px;
  letter-spacing: -0.01em;
}
.lead {
  margin: 0;
  color: var(--label-2);
  font-size: 15px;
  line-height: 24px;
}
.example {
  margin-top: -8px;
  padding: 0;
  border: 0;
  background: none;
  color: var(--accent);
  font-size: 13px;
  cursor: pointer;
}
.example:hover {
  text-decoration: underline;
  text-underline-offset: 3px;
}
.hints {
  display: grid;
  gap: 8px;
  width: 100%;
  margin: 4px 0 0;
  padding: 16px 0 0;
  border-top: 1px solid var(--separator);
  list-style: none;
  color: var(--label-2);
  font-size: 12px;
  line-height: 16px;
}
.hints li {
  display: grid;
  grid-template-columns: 132px minmax(0, 1fr);
  align-items: center;
}
.keys {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  color: var(--label-2);
}
kbd {
  min-width: 20px;
  padding: 1px 6px;
  border-radius: 5px;
  background: var(--card);
  box-shadow:
    inset 0 0 0 1px var(--separator-strong),
    0 1px 0 var(--separator-strong);
  color: var(--label);
  font: inherit;
  font-size: 11px;
  line-height: 14px;
  text-align: center;
}
.loading {
  display: grid;
  gap: 12px;
  justify-items: center;
  width: min(320px, 100%);
}
.loading-title {
  margin: 0;
  font-size: 15px;
  font-weight: 600;
  line-height: 20px;
}
.meter {
  width: 100%;
  height: 6px;
  border-radius: 3px;
  background: var(--fill-strong);
  overflow: hidden;
}
.meter span {
  display: block;
  height: 100%;
  border-radius: inherit;
  background: var(--accent);
  transform-origin: 0 0;
  transition: transform 300ms var(--ease);
}
.meter .indeterminate {
  width: 32%;
  animation: sweep 1.2s var(--ease) infinite;
}
@keyframes sweep {
  from {
    transform: translateX(-100%);
  }
  to {
    transform: translateX(320%);
  }
}
.loading-count {
  margin: 0;
  color: var(--label-2);
  font-size: 12px;
  line-height: 16px;
}
.preview {
  display: grid;
  gap: 12px;
  margin: 0;
  padding: 20px;
  border-radius: 20px;
  background: var(--card);
  box-shadow:
    0 0 0 1px var(--separator),
    var(--lift-shadow);
}
.preview svg {
  display: block;
  width: 100%;
  height: auto;
  overflow: visible;
}
.p-tick {
  stroke: var(--separator);
}
.p-axis text {
  font-size: 11px;
  fill: var(--label-2);
}
.p-now {
  stroke: var(--now);
  stroke-width: 1.5;
}
.p-now-pill {
  fill: var(--now-fill);
}
.p-axis .p-now-text {
  fill: #fff;
  font-weight: 600;
}
.p-face {
  fill: var(--card);
  stroke: var(--separator-strong);
}
.p-pin {
  stroke: var(--label-3);
}
.p-pin-dot {
  fill: var(--label-3);
}
.p-num {
  font-size: 11px;
  fill: var(--label-2);
}
.p-line {
  fill: var(--fill-strong);
}
.p-state {
  fill: none;
  stroke-width: 1.5;
}
.p-state.open {
  stroke: var(--state-open);
}
.p-state.done {
  stroke: var(--state-done);
}
.p-edge {
  fill: none;
  stroke-width: 2;
}
.p-edge.blocks,
figcaption .blocks {
  stroke: var(--edge-blocks);
  background: var(--edge-blocks);
}
.p-edge.closes,
figcaption .closes {
  stroke: var(--edge-closes);
  background: var(--edge-closes);
}
.p-edge.base {
  stroke: var(--edge-base);
  stroke-dasharray: 8 4;
}
figcaption .base {
  background: repeating-linear-gradient(90deg, var(--edge-base) 0 6px, transparent 6px 9px);
}
.p-edge.parent,
figcaption .parent {
  stroke: var(--edge-parent);
  stroke-width: 2.5;
  background: var(--edge-parent);
}
figcaption {
  display: flex;
  flex-wrap: wrap;
  gap: 8px 16px;
  color: var(--label-2);
  font-size: 12px;
  line-height: 16px;
}
figcaption span {
  display: inline-flex;
  align-items: center;
  gap: 8px;
}
figcaption i {
  width: 16px;
  height: 2px;
  border-radius: 1px;
}
@media (max-width: 960px) {
  .intro {
    grid-template-columns: minmax(0, 1fr);
    gap: 40px;
  }
  .title {
    font-size: 22px;
    line-height: 28px;
  }
}
@media (prefers-reduced-motion: reduce) {
  .meter .indeterminate {
    width: 100%;
    animation: pulse 1.6s ease-in-out infinite alternate;
  }
  @keyframes pulse {
    from {
      opacity: 0.35;
    }
    to {
      opacity: 0.8;
    }
  }
}
</style>
