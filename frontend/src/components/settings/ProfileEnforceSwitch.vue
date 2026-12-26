<template>
  <div
    v-if="visible"
    class="profile-enforce-row toggle-row toggle-row--enforced border-radius"
    :class="{ disabled: disabled }"
  >
    <label class="enforced-label" :for="inputId">{{ enforcedLabelText }}</label>
    <label class="switch">
      <input
        :id="inputId"
        type="checkbox"
        :checked="enforced"
        :disabled="disabled"
        :aria-label="enforcedLabelText"
        @change="onChange"
      />
      <span class="slider round"></span>
      <span class="hidden">{{ enforcedLabelText }}</span>
    </label>
  </div>
</template>

<script>
let idCounter = 0;

export default {
  name: "ProfileEnforceSwitch",
  props: {
    enforced: {
      type: Boolean,
      default: false,
    },
    disabled: {
      type: Boolean,
      default: false,
    },
    visible: {
      type: Boolean,
      default: true,
    },
    targetLabel: {
      type: String,
      default: "",
    },
  },
  emits: {
    "update:enforced": (enforced) => typeof enforced === "boolean",
  },
  data() {
    idCounter += 1;
    return {
      inputId: `profile-enforce-${idCounter}`,
    };
  },
  computed: {
    enforcedLabelText() {
      if (this.targetLabel) {
        return `${this.$t("general.enforce")}: ${this.targetLabel}`;
      }
      return this.$t("general.enforce");
    },
  },
  methods: {
    onChange(event) {
      this.$emit("update:enforced", event.target.checked);
    },
  },
};
</script>

<style scoped>
.profile-enforce-row {
  margin-top: 0;
}

.profile-enforce-row.disabled {
  opacity: 0.5;
}

.enforced-label {
  flex: 1;
  min-width: 0;
  padding-right: 0.75em;
  cursor: pointer;
  user-select: none;
  font-size: 0.9375rem;
}

.switch {
  position: relative;
  display: inline-block;
  flex-shrink: 0;
  width: 2.5rem;
  height: 1.5rem;
  padding-right: 0;
}

.switch input {
  opacity: 0;
  width: 0;
  height: 0;
  outline: none;
}

.slider {
  position: absolute;
  cursor: pointer;
  inset: 0;
  box-sizing: border-box;
  border: 1px solid var(--divider);
  border-radius: var(--radius-full);
  transition: background-color var(--motion-fast) var(--ease-standard), border-color var(--motion-fast) var(--ease-standard);
  background-color: var(--surfaceSecondary);
}

.slider::before {
  position: absolute;
  content: "";
  height: 1.125rem;
  width: 1.125rem;
  left: 0.1875rem;
  bottom: 0.1875rem;
  background-color: var(--surfacePrimary);
  border-radius: var(--radius-full);
  transition: transform var(--motion-fast) var(--ease-standard), background-color var(--motion-fast) var(--ease-standard);
}

input:checked + .slider {
  background-color: var(--primaryColor);
  border-color: var(--primaryColor);
}

input:focus-visible + .slider {
  outline: var(--focus-ring);
  outline-offset: var(--focus-ring-offset, 2px);
}

input:checked + .slider::before {
  transform: translateX(1rem);
}

.slider.round {
  border-radius: var(--radius-full);
}

.slider.round::before {
  border-radius: var(--radius-full);
}

input:disabled + .slider {
  cursor: not-allowed;
  background-color: color-mix(in srgb, var(--surfaceSecondary) 70%, var(--divider));
}

input:disabled:checked + .slider {
  background-color: color-mix(in srgb, var(--primaryColor) 45%, var(--surfaceSecondary));
}
:global(.dark-mode) .slider::before {
  background-color: var(--textPrimary);
}
</style>
