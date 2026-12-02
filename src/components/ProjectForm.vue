<script setup lang="ts">
import { ref, useId } from "vue";

const {
  busy = false,
  error = null,
  size = "regular",
} = defineProps<{
  busy?: boolean;
  error?: string | null;
  size?: "regular" | "large";
}>();

const emit = defineEmits<{ submit: [] }>();

const input = defineModel<string>({ required: true });

const field = ref<HTMLInputElement | null>(null);
const errorId = useId();

defineExpose({ focus: () => field.value?.select() });
</script>

<template>
  <form class="form" :class="size" novalidate @submit.prevent="emit('submit')">
    <div class="row">
      <input
        ref="field"
        v-model="input"
        aria-label="GitHub Project の URL か OWNER/番号"
        autocomplete="off"
        :aria-invalid="error ? true : undefined"
        :aria-describedby="error ? errorId : undefined"
        placeholder="OWNER/N または Project の URL"
        spellcheck="false"
        type="text"
      />
      <button type="submit" :disabled="busy">{{ busy ? "読み込み中…" : "開く" }}</button>
    </div>
    <p v-if="error" :id="errorId" class="error" role="alert">{{ error }}</p>
  </form>
</template>

<style scoped>
.form {
  display: grid;
  gap: 8px;
  width: 100%;
}
.row {
  display: flex;
  gap: 8px;
}
input {
  flex: 1;
  min-width: 0;
  height: 28px;
  padding: 0 10px;
  border: 0;
  border-radius: 8px;
  background: var(--card);
  box-shadow:
    inset 0 0 0 1px var(--control-border),
    0 1px 1px var(--shadow-soft);
  transition: box-shadow var(--fast) var(--ease);
}
input[aria-invalid] {
  box-shadow: inset 0 0 0 1px var(--state-closed);
}
input:focus-visible {
  outline: none;
  box-shadow:
    inset 0 0 0 1px var(--accent),
    0 0 0 2px var(--accent);
}
input[aria-invalid]:focus-visible {
  box-shadow:
    inset 0 0 0 1px var(--state-closed),
    0 0 0 2px var(--state-closed);
}
button {
  flex: none;
  min-width: 64px;
  height: 28px;
  padding: 0 14px;
  border: 0;
  border-radius: 14px;
  background: var(--accent-fill);
  color: var(--on-accent);
  font-weight: 600;
  cursor: pointer;
  transition:
    filter var(--fast) var(--ease),
    opacity var(--fast) var(--ease);
}
button:hover {
  filter: brightness(0.94);
}
button:active {
  filter: brightness(0.86);
}
button:disabled {
  opacity: 0.55;
  cursor: progress;
}
.large input {
  height: 36px;
  padding: 0 14px;
  border-radius: 10px;
  font-size: 15px;
}
.large button {
  height: 36px;
  min-width: 80px;
  padding: 0 18px;
  border-radius: 18px;
  font-size: 15px;
}
.error {
  margin: 0;
  color: var(--state-closed);
  font-size: 12px;
  line-height: 16px;
}
</style>
