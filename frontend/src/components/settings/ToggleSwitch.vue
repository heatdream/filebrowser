<template>
  <div
    class="toggle-container"
    :class="{
      'toggle-container--enforceable': enforceable,
      'toggle-container--neutral': variant === 'neutral',
    }"
  >
    <div
      class="toggle-row toggle-row--value"
      :class="{
        'toggle-row--disabled': disabled,
        'border-radius': enforceable,
        'toggle-row--icon-mode': iconMode,
      }"
      @mouseenter="showValueRowTooltipIfNeeded"
      @mouseleave="hideTooltip"
    >
      <template v-if="iconMode">
        <div class="toggle-icon-cluster">
          <label class="switch switch--icon-mode">
            <input
              type="checkbox"
              :checked="modelValue"
              @change="updateValue"
              :aria-label="effectiveAriaLabel"
              :disabled="disabled"
            />
            <span class="slider round">
              <span class="slider-icons" aria-hidden="true">
                <i
                  class="slider-icon slider-icon--slot"
                  :class="[
                    iconClass,
                    { 'slider-icon--active': modelValue },
                  ]"
                >{{ onIcon }}</i>
                <i
                  class="slider-icon slider-icon--slot"
                  :class="[
                    iconClass,
                    { 'slider-icon--active': !modelValue },
                  ]"
                >{{ offIcon }}</i>
              </span>
              <span class="slider-knob" aria-hidden="true"></span>
            </span>
          </label>
        </div>
      </template>
      <template v-else>
        <div class="toggle-name-container">
          <span class="toggle-name">{{ name }}</span>
          <HelpTooltipIcon v-if="description" :text="description" />
        </div>
        <label class="switch">
          <input
            type="checkbox"
            :checked="modelValue"
            @change="updateValue"
            :aria-label="effectiveAriaLabel"
            :disabled="disabled"
          />
          <span class="slider round"></span>
          <span class="hidden">{{ effectiveAriaLabel }}</span>
        </label>
      </template>
    </div>
    <div
      v-if="enforceable"
      class="toggle-row toggle-row--enforced border-radius"
      :class="{ 'toggle-row--disabled': enforcementDisabled }"
    >
      <span class="enforced-label">{{ enforcedLabelText }}</span>
      <label class="switch">
        <input
          :id="enforcedInputId"
          type="checkbox"
          :checked="enforced"
          :disabled="enforcementDisabled"
          :aria-label="enforcedLabelText"
          @change="updateEnforced"
        />
        <span class="slider round"></span>
        <span class="hidden">{{ enforcedLabelText }}</span>
      </label>
    </div>
  </div>
</template>

<script>
import HelpTooltipIcon from "@/components/HelpTooltipIcon.vue";
import {
  hideInteractiveTooltip,
  showHoverTooltip,
} from "@/utils/tooltipHelp.js";

let enforcedIdCounter = 0;

export default {
  name: "ToggleSwitch",
  components: { HelpTooltipIcon },
  props: {
    modelValue: {
      type: Boolean,
      required: true,
    },
    name: {
      type: String,
      required: true,
    },
    description: {
      type: String,
      required: false,
      default: "",
    },
    ariaLabel: {
      type: String,
      required: false,
      default: "",
    },
    disabled: {
      type: Boolean,
      required: false,
      default: false,
    },
    enforcementDisabled: {
      type: Boolean,
      required: false,
      default: false,
    },
    enforceable: {
      type: Boolean,
      default: false,
    },
    enforced: {
      type: Boolean,
      default: false,
    },
    enforcementLocked: {
      type: Boolean,
      default: false,
    },
    valueTooltip: {
      type: String,
      default: "",
    },
    variant: {
      type: String,
      default: "primary",
      validator: (v) => ["primary", "neutral"].includes(v),
    },
    offIcon: {
      type: String,
      default: "",
    },
    onIcon: {
      type: String,
      default: "",
    },
    iconOutlined: {
      type: Boolean,
      default: false,
    },
  },
  data() {
    enforcedIdCounter += 1;
    return {
      enforcedInputId: `toggle-enforced-${enforcedIdCounter}`,
    };
  },
  computed: {
    iconMode() {
      return Boolean(this.offIcon && this.onIcon);
    },
    iconClass() {
      return this.iconOutlined ? "material-symbols-outlined" : "material-symbols";
    },
    effectiveAriaLabel() {
      return this.ariaLabel || this.name;
    },
    enforcedLabelText() {
      return this.$t("general.enforce");
    },
  },
  emits: {
    "update:modelValue": (checked) => typeof checked === "boolean",
    "update:enforced": (enforced) => typeof enforced === "boolean",
  },
  methods: {
    updateValue(event) {
      this.$emit("update:modelValue", event.target.checked);
    },
    updateEnforced(event) {
      this.$emit("update:enforced", event.target.checked);
    },
    showValueRowTooltipIfNeeded(event) {
      if (!this.disabled) {
        return;
      }
      if (this.valueTooltip) {
        showHoverTooltip(this.valueTooltip, event);
        return;
      }
      if (this.enforcementLocked) {
        showHoverTooltip(this.$t("profileSettings.enforcedByAdmin"), event);
      }
    },
    hideTooltip() {
      hideInteractiveTooltip();
    },
  },
};
</script>

<style scoped>
.toggle-container {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 0.9375rem;
}

.toggle-container--enforceable {
  flex-direction: column;
  align-items: stretch;
  gap: 0;
  padding: 0;
}

.toggle-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  width: 100%;
}

.toggle-row--icon-mode {
  justify-content: center;
}

.toggle-icon-cluster {
  display: flex;
  align-items: center;
  justify-content: center;
}

.enforced-label {
  user-select: none;
  font-size: 0.9375rem;
}

.toggle-row--enforced .enforced-label {
  flex: 0 1 auto;
  min-width: 0;
  padding-right: 0.75em;
}

.toggle-name-container {
  display: flex;
  align-items: center;
}

.tooltip-info-icon {
  font-size: 1.1rem;
  cursor: pointer;
}

.switch {
  position: relative;
  display: inline-block;
  flex-shrink: 0;
  width: 2.5rem;
  height: 1.5rem;
  padding-right: 0;
}

.switch--icon-mode {
  width: 4rem;
  height: 1.75rem;
  padding-right: 0;
  flex-shrink: 0;
}

.slider::before {
  position: absolute;
  content: "";
  height: 1.125rem;
  width: 1.125rem;
  left: 0.1875rem;
  bottom: 0.1875rem;
  background-color: var(--switch-knob-bg);
  border-radius: 50%;
  transition: transform var(--motion-fast) var(--ease-standard), background-color var(--motion-fast) var(--ease-standard);
}

.switch--icon-mode .slider::before {
  content: none;
  display: none;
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

.switch--icon-mode .slider {
  overflow: hidden;
}

.switch--icon-mode .slider-icons {
  position: absolute;
  inset: 0;
  z-index: 1;
  display: flex;
  align-items: center;
  justify-content: space-between;
  box-sizing: border-box;
  padding: 0 0.42em;
  pointer-events: none;
}

.switch--icon-mode .slider-icon--slot {
  flex: 1;
  font-size: 1.05rem;
  line-height: 1;
  text-align: center;
  color: var(--textSecondary);
  opacity: 0.55;
  user-select: none;
  transition: color var(--motion-fast) var(--ease-standard), opacity var(--motion-fast) var(--ease-standard);
}

.switch--icon-mode .slider-icon--active {
  color: var(--textPrimary);
  opacity: 1;
}

.switch--icon-mode .slider-knob {
  position: absolute;
  bottom: 0.25rem;
  left: 0.25rem;
  box-sizing: border-box;
  width: 1.25rem;
  height: 1.25rem;
  background-color: var(--switch-knob-bg);
  border-radius: 50%;
  transition: transform var(--motion-fast) var(--ease-standard), background-color var(--motion-fast) var(--ease-standard);
  z-index: 2;
  transform: translateX(0);
}

.toggle-container--neutral .slider-knob,
.toggle-container--neutral .slider::before {
  background-color: var(--switch-knob-bg);
}

.switch--icon-mode input:checked + .slider .slider-knob {
  transform: translateX(2.25rem);
}

.switch input {
  opacity: 0;
  width: 0;
  height: 0;
  outline: none;
}

.toggle-container--neutral .slider {
  background-color: var(--surfaceSecondary);
}

.toggle-row--disabled .slider {
  cursor: not-allowed;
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

.toggle-container--neutral input:checked + .slider {
  background-color: var(--surfaceSecondary);
  border-color: var(--divider);
}

.slider.round {
  border-radius: var(--radius-full);
}

.slider.round::before {
  border-radius: var(--radius-full);
}

.toggle-row--disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.toggle-row--disabled .toggle-name {
  color: var(--textSecondary);
}

.toggle-row--disabled input:disabled + .slider {
  cursor: not-allowed;
  background-color: color-mix(in srgb, var(--surfaceSecondary) 70%, var(--divider));
}

.toggle-row--disabled input:disabled:checked + .slider {
  background-color: color-mix(in srgb, var(--primaryColor) 45%, var(--surfaceSecondary));
}

.toggle-container--neutral .toggle-row--disabled input:disabled:checked + .slider {
  background-color: color-mix(in srgb, var(--surfaceSecondary) 70%, var(--divider));
}
</style>
