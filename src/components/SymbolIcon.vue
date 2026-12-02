<script setup lang="ts">
export type SymbolName =
  | "sidebar"
  | "chevronDown"
  | "chevronUp"
  | "search"
  | "minus"
  | "plus"
  | "fit"
  | "check"
  | "checkCircle"
  | "xCircle"
  | "clock"
  | "arrowUpRight"
  | "reload"
  | "graph";

const { name, size = 16 } = defineProps<{ name: SymbolName; size?: number }>();

const paths: Record<SymbolName, string> = {
  sidebar:
    "M3.75 2.75h8.5a2 2 0 0 1 2 2v6.5a2 2 0 0 1-2 2h-8.5a2 2 0 0 1-2-2v-6.5a2 2 0 0 1 2-2ZM6.25 2.75v10.5",
  chevronDown: "M4.5 6.25 8 9.75l3.5-3.5",
  chevronUp: "M4.5 9.75 8 6.25l3.5 3.5",
  search: "M7 11.25a4.25 4.25 0 1 0 0-8.5 4.25 4.25 0 0 0 0 8.5ZM10.1 10.1l3.15 3.15",
  minus: "M3.75 8h8.5",
  plus: "M3.75 8h8.5M8 3.75v8.5",
  fit: "M2.75 6V2.75H6M10 2.75h3.25V6M13.25 10v3.25H10M6 13.25H2.75V10",
  check: "M4 8.25l2.5 2.5L12 5.25",
  checkCircle: "M8 14.25a6.25 6.25 0 1 0 0-12.5 6.25 6.25 0 0 0 0 12.5ZM5.25 8.25l1.9 1.9 3.6-3.8",
  xCircle:
    "M8 14.25a6.25 6.25 0 1 0 0-12.5 6.25 6.25 0 0 0 0 12.5ZM5.75 5.75l4.5 4.5M10.25 5.75l-4.5 4.5",
  clock: "M8 14.25a6.25 6.25 0 1 0 0-12.5 6.25 6.25 0 0 0 0 12.5ZM8 4.75V8l2.25 1.5",
  arrowUpRight: "M5.25 10.75l5.5-5.5M6.25 5.25h4.5v4.5",
  reload: "M13.25 8a5.25 5.25 0 1 1-1.54-3.71M12.25 2.25v2.5h-2.5",
  graph: "M2.75 12.25 5.75 6.5l3.5 3 4-6.25",
};
</script>

<template>
  <svg
    aria-hidden="true"
    class="symbol"
    :height="size"
    :width="size"
    fill="none"
    stroke="currentColor"
    stroke-linecap="round"
    stroke-linejoin="round"
    stroke-width="1.5"
    viewBox="0 0 16 16"
  >
    <path :d="paths[name]" />
  </svg>
</template>

<style scoped>
.symbol {
  display: block;
  flex: none;
}
</style>
