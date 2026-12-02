<script setup lang="ts">
import { computed } from "vue";
import type { DetailEntry } from "../composables/useDetails.ts";
import type { GraphEdge, GraphNode } from "../model/types.ts";
import {
  checkLabel,
  decisionLabel,
  formatDate,
  formatNumber,
  formatSpan,
  labelTextColor,
  relationText,
  reviewLabel,
  safeHref,
  stateLabels,
  toneOfReview,
  type SignalTone,
} from "../ui/labels.ts";
import BodyFrame from "./BodyFrame.vue";
import SymbolIcon, { type SymbolName } from "./SymbolIcon.vue";

const { node, entry, relations } = defineProps<{
  node: GraphNode;
  entry: DetailEntry | undefined;
  relations: { edge: GraphEdge; other: GraphNode; outgoing: boolean }[];
}>();

const emit = defineEmits<{ reload: []; jump: [id: string] }>();

const detail = computed(() => (entry?.status === "ready" ? entry.detail : null));

const openedAt = Date.now();

const subProgress = computed(() => {
  const s = detail.value?.subIssues;
  return s && s.total > 0 ? Math.round((s.completed / s.total) * 100) : null;
});

const toneIcon: Record<SignalTone, SymbolName> = {
  ok: "checkCircle",
  bad: "xCircle",
  neutral: "clock",
};
</script>

<template>
  <section class="detail" data-plane-scroll @click.stop>
    <div class="actions">
      <a
        v-if="safeHref(node.url)"
        class="action"
        :href="safeHref(node.url)"
        rel="noopener noreferrer"
        target="_blank"
      >GitHub で開く<SymbolIcon name="arrowUpRight" :size="14" /></a>
      <button
        v-if="entry && entry.status !== 'loading'"
        type="button"
        class="action plain"
        @click="emit('reload')"
      >
        <SymbolIcon name="reload" :size="14" />再取得
      </button>
    </div>

    <dl class="facts">
      <dt>状態</dt>
      <dd>{{ stateLabels[node.state] }}</dd>
      <dt>作成</dt>
      <dd>{{ formatDate(node.createdAt) }}</dd>
      <template v-if="node.endedAt">
        <dt>{{ node.state === "merged" ? "マージ" : "クローズ" }}</dt>
        <dd>
          {{ formatDate(node.endedAt) }}<span class="muted">
            （{{ formatSpan(node.createdAt, node.endedAt) }}）</span>
        </dd>
      </template>
      <template v-else>
        <dt>経過</dt>
        <dd>{{ formatSpan(node.createdAt, openedAt) }}</dd>
      </template>
      <template v-if="node.kind === 'pr'">
        <dt>ブランチ</dt>
        <dd class="branch">
          <code>{{ node.baseRefName }}</code><span aria-hidden="true" class="muted">←</span><code>{{
            node.headRefName
          }}</code>
        </dd>
      </template>
      <template v-if="detail">
        <template v-if="detail.author">
          <dt>作成者</dt>
          <dd class="person">
            <img :src="detail.author.avatarUrl" alt="" height="16" width="16" />{{ detail.author.login }}
          </dd>
        </template>
        <template v-if="detail.assignees.length">
          <dt>担当</dt>
          <dd class="person">
            <span class="avatars">
              <img
                v-for="a in detail.assignees"
                :key="a.login"
                :src="a.avatarUrl"
                alt=""
                height="16"
                width="16"
              />
            </span>
            {{ detail.assignees.map((a) => a.login).join(", ") }}
          </dd>
        </template>
        <template v-if="detail.issueType">
          <dt>種別</dt>
          <dd>{{ detail.issueType }}</dd>
        </template>
        <template v-if="detail.milestone">
          <dt>マイルストーン</dt>
          <dd>{{ detail.milestone }}</dd>
        </template>
        <template v-for="f in detail.fields" :key="f.name">
          <dt>{{ f.name }}</dt>
          <dd>{{ f.value }}</dd>
        </template>
        <template v-if="detail.pr">
          <dt>差分</dt>
          <dd>
            <span class="add">+{{ formatNumber(detail.pr.additions) }}</span>
            <span class="del">−{{ formatNumber(detail.pr.deletions) }}</span>
            <span class="muted"
            >{{ detail.pr.changedFiles }} ファイル · {{ detail.pr.commits }} コミット</span>
          </dd>
          <template v-if="detail.pr.checks">
            <dt>CI</dt>
            <dd class="signal" :class="`tone-${checkLabel(detail.pr.checks).tone}`">
              <SymbolIcon :name="toneIcon[checkLabel(detail.pr.checks).tone]" :size="14" />{{
                checkLabel(detail.pr.checks).label
              }}
            </dd>
          </template>
          <template v-if="detail.pr.reviewDecision">
            <dt>レビュー</dt>
            <dd class="signal" :class="`tone-${toneOfReview(detail.pr.reviewDecision)}`">
              <SymbolIcon :name="toneIcon[toneOfReview(detail.pr.reviewDecision)]" :size="14" />{{
                decisionLabel(detail.pr.reviewDecision)
              }}
            </dd>
          </template>
          <template v-if="detail.pr.mergedBy">
            <dt>マージした人</dt>
            <dd>{{ detail.pr.mergedBy }}</dd>
          </template>
        </template>
        <template v-if="subProgress !== null && detail.subIssues">
          <dt>サブIssue</dt>
          <dd class="progress">
            <span>{{ detail.subIssues.completed }} / {{ detail.subIssues.total }}</span>
            <span
              aria-label="完了したサブIssue"
              class="bar"
              role="progressbar"
              :aria-valuenow="subProgress"
              aria-valuemax="100"
            ><span :style="{ width: `${subProgress}%` }" /></span>
          </dd>
        </template>
        <template
          v-if="
            detail.dependencies && (detail.dependencies.blockedBy || detail.dependencies.blocking)
          "
        >
          <dt>依存</dt>
          <dd>
            ブロックされている {{ detail.dependencies.blockedBy }} · ブロックしている
            {{ detail.dependencies.blocking }}
          </dd>
        </template>
      </template>
    </dl>

    <p v-if="!entry || entry.status === 'loading'" class="note">
      <span aria-hidden="true" class="spinner" />詳細を取得中
    </p>
    <p v-else-if="entry.status === 'error'" class="note error">
      詳細を取得できませんでした（{{ entry.message }}）
      <button type="button" class="retry" @click="emit('reload')">再試行</button>
    </p>

    <div v-if="detail && detail.labels.length" class="labels">
      <span
        v-for="l in detail.labels"
        :key="l.name"
        class="label"
        :style="{ background: `#${l.color}`, color: labelTextColor(l.color) }"
      >{{ l.name }}</span>
    </div>

    <section
      v-if="detail?.pr && (detail.pr.reviews.length || detail.pr.requested.length)"
      class="group"
    >
      <h4>レビュアー</h4>
      <ul class="rows">
        <li
          v-for="r in detail.pr.reviews"
          :key="r.login"
          class="signal"
          :class="`tone-${toneOfReview(r.state)}`"
        >
          <SymbolIcon :name="toneIcon[toneOfReview(r.state)]" :size="14" />
          <span class="who">{{ r.login }}</span>
          <span class="muted">{{ reviewLabel(r.state) }}</span>
        </li>
        <li v-for="r in detail.pr.requested" :key="r" class="signal tone-neutral">
          <SymbolIcon name="clock" :size="14" />
          <span class="who">{{ r }}</span>
          <span class="muted">依頼中</span>
        </li>
      </ul>
    </section>

    <section v-if="relations.length" class="group">
      <h4>関係</h4>
      <ul class="rows">
        <li v-for="r in relations" :key="r.edge.id" class="relation">
          <span class="rel-kind">
            <svg aria-hidden="true" height="8" width="16">
              <line x1="0" x2="16" y1="4" y2="4" :class="`k-${r.edge.kind}`" />
            </svg>
            {{ relationText[r.edge.kind][r.outgoing ? "out" : "in"] }}
          </span>
          <button type="button" class="rel-target" @click="emit('jump', r.other.id)">
            <span v-if="r.other.number" class="rel-num">#{{ r.other.number }}</span>
            {{ r.other.title }}
          </button>
        </li>
      </ul>
    </section>

    <template v-if="detail">
      <section class="group">
        <h4>本文</h4>
        <div v-if="detail.bodyHtml" class="body">
          <BodyFrame :html="detail.bodyHtml" />
        </div>
        <p v-else-if="detail.bodyText" class="body text">{{ detail.bodyText }}</p>
        <p v-else class="note">本文はありません</p>
      </section>

      <section v-if="detail.comments.length" class="group">
        <h4>
          コメント<span class="muted"
          >（{{ detail.commentCount }} 件のうち最新 {{ detail.comments.length }} 件）</span>
        </h4>
        <article v-for="c in detail.comments" :key="c.url" class="comment">
          <header>
            <img v-if="c.avatarUrl" :src="c.avatarUrl" alt="" height="16" width="16" />
            <span class="who">{{ c.author }}</span>
            <a :href="safeHref(c.url)" rel="noopener noreferrer" target="_blank">{{
              formatDate(c.createdAt)
            }}</a>
          </header>
          <p>{{ c.text }}</p>
        </article>
      </section>
    </template>
  </section>
</template>

<style scoped>
.detail {
  display: grid;
  grid-template-columns: minmax(0, 1fr);
  gap: 16px;
  max-height: 464px;
  padding: 4px 16px 16px;
  overflow: auto;
  overscroll-behavior: contain;
  scrollbar-gutter: stable;
  cursor: auto;
  user-select: text;
  animation: rise var(--enter) var(--ease);
}
@keyframes rise {
  from {
    opacity: 0;
    transform: translateY(6px);
  }
}
@keyframes appear {
  from {
    opacity: 0;
  }
}
.actions {
  display: flex;
  gap: 8px;
  align-items: center;
}
.action {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  height: 24px;
  padding: 0 10px;
  border: 0;
  border-radius: 12px;
  background: var(--fill-strong);
  color: var(--label);
  font-size: 12px;
  text-decoration: none;
  cursor: pointer;
  transition: background-color var(--fast) var(--ease);
}
.action:hover {
  box-shadow: inset 0 0 0 1px var(--separator-strong);
}
.action.plain {
  background: none;
  color: var(--label-2);
}
.action.plain:hover {
  background: var(--fill);
  color: var(--label);
}
.facts {
  display: grid;
  grid-template-columns: 88px minmax(0, 1fr);
  gap: 6px 12px;
  margin: 0;
  padding: 12px 0 0;
  border-top: 1px solid var(--separator);
  font-size: 13px;
  line-height: 18px;
}
.facts dt {
  color: var(--label-2);
}
.facts dd {
  margin: 0;
  min-width: 0;
  overflow-wrap: anywhere;
}
.muted {
  color: var(--label-2);
}
code {
  font-family: var(--font-mono);
  font-size: 12px;
}
.branch {
  display: flex;
  gap: 6px;
  min-width: 0;
}
.branch code {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.person {
  display: flex;
  align-items: center;
  gap: 6px;
}
.person img {
  border-radius: 50%;
}
.avatars {
  display: inline-flex;
}
.avatars img + img {
  margin-left: -4px;
  box-shadow: 0 0 0 1.5px var(--card);
}
.add {
  color: var(--state-open);
  margin-right: 6px;
}
.del {
  color: var(--state-closed);
  margin-right: 8px;
}
.signal {
  display: flex;
  align-items: center;
  gap: 6px;
}
.tone-ok :deep(.symbol) {
  color: var(--state-open);
}
.tone-bad :deep(.symbol) {
  color: var(--state-closed);
}
.tone-neutral :deep(.symbol) {
  color: var(--label-2);
}
.progress {
  display: flex;
  align-items: center;
  gap: 12px;
}
.bar {
  flex: 1;
  height: 6px;
  border-radius: 3px;
  background: var(--fill-strong);
  overflow: hidden;
}
.bar span {
  display: block;
  height: 100%;
  border-radius: inherit;
  background: var(--state-done);
}
.labels {
  display: flex;
  flex-wrap: wrap;
  gap: 4px;
}
.label {
  padding: 0 8px;
  border-radius: 10px;
  font-size: 12px;
  font-weight: 500;
  line-height: 20px;
}
.group {
  display: grid;
  gap: 8px;
  padding-top: 12px;
  border-top: 1px solid var(--separator);
}
h4 {
  margin: 0;
  color: var(--label-2);
  font-size: 11px;
  font-weight: 600;
  line-height: 14px;
}
.rows {
  display: grid;
  gap: 2px;
  margin: 0;
  padding: 0;
  list-style: none;
}
.rows .muted {
  margin-left: auto;
  font-size: 12px;
}
.who {
  font-weight: 500;
}
.relation {
  display: grid;
  grid-template-columns: 132px minmax(0, 1fr);
  gap: 8px;
  align-items: center;
}
.rel-kind {
  display: flex;
  align-items: center;
  gap: 8px;
  white-space: nowrap;
  color: var(--label-2);
  font-size: 12px;
}
.rel-kind line {
  stroke-width: 2;
}
.k-blocks {
  stroke: var(--edge-blocks);
}
.k-parent {
  stroke: var(--edge-parent);
}
.rel-kind .k-parent {
  stroke-width: 2.5;
}
.k-relates {
  stroke: var(--edge-relates);
  stroke-dasharray: 4 3;
}
.k-duplicate {
  stroke: var(--edge-duplicate);
  stroke-dasharray: 1.5 3;
}
.k-closes {
  stroke: var(--edge-closes);
}
.k-base {
  stroke: var(--edge-base);
  stroke-dasharray: 6 3;
}
.k-stack {
  stroke: var(--edge-stack);
}
.rel-kind .k-stack {
  stroke-width: 3;
}
.rel-target {
  display: block;
  min-width: 0;
  height: 24px;
  padding: 0 6px;
  margin: 0 -6px;
  border: 0;
  border-radius: 6px;
  background: none;
  cursor: pointer;
  text-align: left;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
  transition: background-color var(--fast) var(--ease);
}
.rel-target:hover {
  background: var(--fill);
}
.rel-num {
  color: var(--label-2);
}
.body.text {
  margin: 0;
  white-space: pre-wrap;
}
.comment {
  display: grid;
  gap: 4px;
}
.comment + .comment {
  padding-top: 8px;
  border-top: 1px solid var(--separator);
}
.comment header {
  display: flex;
  gap: 6px;
  align-items: center;
  font-size: 12px;
}
.comment header img {
  border-radius: 50%;
}
.comment header a {
  margin-left: auto;
  color: var(--label-2);
  text-decoration: none;
}
.comment header a:hover {
  color: var(--accent);
}
.comment p {
  margin: 0;
  color: var(--label-2);
  white-space: pre-wrap;
  display: -webkit-box;
  -webkit-line-clamp: 6;
  -webkit-box-orient: vertical;
  overflow: hidden;
}
.note {
  display: flex;
  gap: 8px;
  align-items: center;
  margin: 0;
  color: var(--label-2);
}
.note.error {
  color: var(--state-closed);
}
.retry {
  padding: 0;
  border: 0;
  background: none;
  color: var(--accent);
  cursor: pointer;
}
.retry:hover {
  text-decoration: underline;
}
.spinner {
  width: 14px;
  height: 14px;
  border-radius: 50%;
  border: 2px solid var(--fill-strong);
  border-top-color: var(--label-2);
  animation: spin 0.8s linear infinite;
}
@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}
@media (prefers-reduced-motion: reduce) {
  .detail {
    animation-name: appear;
  }
}
</style>
