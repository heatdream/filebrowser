<template>
  <transition-group name="toast" tag="div" class="toast-container">
    <div
      v-for="toast in toasts"
      :key="toast.id"
      :class="['toast', `toast--${toast.type}`]"
    >
      <i v-if="toast.icon" :class="getIconClass(toast.icon)">{{ toast.icon }}</i>
      <span class="toast-message">{{ toast.message }}</span>
    </div>
  </transition-group>
</template>

<script>
import { getIconClass } from "@/utils/material-symbols.js";

export default {
  name: "Toast",
  props: {
    toasts: {
      type: Array,
      default: () => [],
    },
  },
  methods: {
    getIconClass,
  },
};
</script>

<style scoped>
.toast-container {
  position: fixed;
  bottom: 2em;
  left: 50%;
  transform: translateX(-50%);
  z-index: 10000;
  display: flex;
  flex-direction: column;
  gap: 0.5em;
  pointer-events: none;
}

.toast {
  padding: 0.65em 0.9em;
  display: flex;
  align-items: center;
  gap: 0.5em;
  border-radius: var(--radius-md);
  background: var(--surfacePrimary);
  color: var(--textPrimary);
  box-shadow: var(--elevation-2);
  font-size: var(--text-md);
  font-weight: 500;
  min-width: 250px;
  max-width: 500px;
  border: 1px solid var(--divider);
}

/* Toast Types - subtle border tint and colored icon for theme-safe contrast */
.toast--success {
  border-color: color-mix(in srgb, var(--icon-green) 40%, var(--divider));
}

.toast--error {
  border-color: color-mix(in srgb, var(--icon-red) 40%, var(--divider));
}

.toast--info {
  border-color: color-mix(in srgb, var(--primaryColor) 40%, var(--divider));
}

.toast--warning {
  border-color: color-mix(in srgb, var(--icon-orange) 40%, var(--divider));
}

.toast i {
  font-size: 1.2em;
  flex-shrink: 0;
}

.toast--success i {
  color: var(--icon-green);
}

.toast--error i {
  color: var(--icon-red);
}

.toast--info i {
  color: var(--primaryColor);
}

.toast--warning i {
  color: var(--icon-orange);
}

.toast-message {
  flex: 1;
}

/* Animations */
.toast-enter-active {
  animation: toast-in var(--motion-base) var(--ease-standard);
}

.toast-leave-active {
  animation: toast-out var(--motion-fast) var(--ease-standard);
}

@keyframes toast-in {
  from {
    opacity: 0;
    transform: translateY(1em);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes toast-out {
  from {
    opacity: 1;
    transform: translateY(0);
  }
  to {
    opacity: 0;
    transform: translateY(1em);
  }
}

/* Responsive */
@media (width <= 768px) {
  .toast-container {
    bottom: 1em;
    left: 1em;
    right: 1em;
    transform: none;
  }
  .toast {
    width: 100%;
    max-width: none;
  }
}
</style>
