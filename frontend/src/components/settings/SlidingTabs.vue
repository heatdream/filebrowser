<template>
  <div
    class="sliding-tabs"
    :class="{ 'sliding-tabs--icon-only': iconOnly }"
    :role="iconOnly ? 'radiogroup' : 'tablist'"
    :style="{ '--tab-count': tabs.length, '--tab-index': activeIndex }"
  >
    <button
      v-for="tab in tabs"
      :key="tab.id"
      type="button"
      class="sliding-tab"
      :class="{ active: tab.id === modelValue }"
      :role="iconOnly ? 'radio' : 'tab'"
      :aria-selected="iconOnly ? undefined : tab.id === modelValue"
      :aria-checked="iconOnly ? tab.id === modelValue : undefined"
      :aria-label="tab.label ? undefined : tab.title"
      :title="tab.title ?? tab.label"
      @click="emit('update:modelValue', tab.id)"
    >
      <i v-if="tab.icon" class="material-symbols">{{ tab.icon }}</i>
      <span v-if="tab.label" class="sliding-tab-label">{{ tab.label }}</span>
      <span v-if="tab.suffix" class="sliding-tab-suffix">{{ tab.suffix }}</span>
    </button>
    <div v-if="activeIndex >= 0" class="sliding-tabs-indicator" aria-hidden="true"></div>
  </div>
</template>

<script setup lang="ts">
import { computed } from "vue";

export interface SlidingTab {
  id: string;
  /** Text of the tab. iconOnly tabs omit it and use only title */
  label?: string;
  icon?: string;
  suffix?: string;
  title?: string;
}

const props = withDefaults(
  defineProps<{
    tabs: SlidingTab[];
    modelValue: string;
    iconOnly?: boolean;
  }>(),
  { iconOnly: false }
);

const emit = defineEmits<{ "update:modelValue": [id: string] }>();
const activeIndex = computed(() => props.tabs.findIndex((tab) => tab.id === props.modelValue));
</script>

<style scoped>
.sliding-tabs {
  --tab-gap: 0.25em;
  --tab-count: 1; /* set inline, from the tabs */
  --tab-index: 0; /* set inline, from the active tab */

  position: relative;
  display: grid;
  grid-auto-flow: column;
  grid-auto-columns: minmax(0, 1fr);
  gap: var(--tab-gap);
}

.sliding-tabs--icon-only {
  --tab-gap: 2px;

  background: var(--surfaceSecondary);
  border-radius: var(--radius-sm);
  overflow: hidden;
}

.sliding-tab {
  position: relative;
  z-index: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.3em;
  min-width: 0;
  min-height: 2rem;
  padding: 0.4em 0.65em;
  border: none;
  border-radius: var(--radius-sm);
  background: transparent;
  color: var(--textSecondary);
  cursor: pointer;
  font-size: var(--text-sm);
  white-space: nowrap;
  user-select: none;
  transition: color var(--motion-fast) var(--ease-standard), background-color var(--motion-fast) var(--ease-standard);
}

.sliding-tab:focus-visible {
  outline: var(--focus-ring);
  outline-offset: -2px;
}

.sliding-tab > i,
.sliding-tab-suffix {
  flex-shrink: 0;
}

.sliding-tabs--icon-only .sliding-tab {
  padding: 0.35rem 0.65rem;
  border-radius: 0;
}

.sliding-tabs--icon-only .sliding-tab > i {
  font-size: 1.35rem;
}

.sliding-tab.active {
  color: var(--primaryColor);
  font-weight: 500;
}

.sliding-tab:hover:not(.active) {
  color: var(--textPrimary);
}

.sliding-tab-label {
  min-width: 0;
  overflow: hidden;
  text-overflow: ellipsis;
}

.sliding-tabs-indicator {
  position: absolute;
  inset: auto auto 0 0;
  z-index: 0;
  height: 2px;
  width: calc((100% - (var(--tab-count) - 1) * var(--tab-gap)) / var(--tab-count));
  transform: translateX(calc(var(--tab-index) * (100% + var(--tab-gap))));
  border-radius: var(--radius-sm);
  background: var(--primaryColor);
  pointer-events: none;
  transition:
    transform var(--motion-base) var(--ease-standard),
    width var(--motion-base) var(--ease-standard);
}

.sliding-tabs--icon-only .sliding-tabs-indicator {
  inset: 0 auto 0 0;
  height: auto;
  border-radius: var(--radius-sm);
  background: var(--surfacePrimary);
  box-shadow: var(--elevation-1);
}
</style>
