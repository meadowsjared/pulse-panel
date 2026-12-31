<template>
  <div class="button-appearance-card">
    <!-- Live Preview -->
    <div class="appearance-preview-col">
      <span class="preview-label">Button Preview</span>
      <div class="sound-button-preview-wrapper">
        <div
          class="sound-button"
          :class="{ 'has-image': !!imageUrl }"
          :style="{
            backgroundColor: imageUrl ? 'transparent' : 'var(--button-color, #23a459)',
            backgroundImage: imageUrl ? `url('${imageUrl}')` : 'none',
          }">
          <span
            v-if="!hideTitle"
            class="button-title"
            :style="{
              color: color,
            }">
            {{ title || 'New Sound' }}
          </span>
        </div>
      </div>
    </div>

    <!-- Appearance Controls -->
    <div class="appearance-controls-col">
      <!-- Button Color Selection -->
      <div class="color-section">
        <span class="field-label">Button Color</span>
        <div class="color-palette">
          <button
            v-for="preset in presetColors"
            :key="preset"
            type="button"
            class="color-swatch"
            :style="{ backgroundColor: preset }"
            :class="{ selected: color === preset }"
            :title="`Select color ${preset}`"
            :aria-label="`Color ${preset}`"
            @click="onSelectColor(preset)"></button>
          <color-picker
            :model-value="color"
            :label="''"
            align="right"
            title="Pick any custom color (RGB/HSL/Hex)"
            @update:model-value="
              val => {
                if (val) onSelectColor(val)
              }
            " />
        </div>
      </div>

      <!-- Row: Hide title -->
      <div class="appearance-options-row">
        <label class="hide-title-checkbox" title="Hide title on soundboard button">
          <input type="checkbox" :checked="hideTitle" @change="onToggleHideTitle" />
          <span class="nowrap">Hide title</span>
        </label>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
const presetColors = [
  '#ffffff',
  '#00ff00',
  '#00e5ff',
  '#2979ff',
  '#7f00ff',
  '#ff2a85',
  '#ff0000',
  '#ff9100',
  '#ffea00',
  '#000000',
]

withDefaults(
  defineProps<{
    title?: string
    imageUrl?: string
    color?: string
    hideTitle?: boolean
  }>(),
  {
    title: '',
    imageUrl: '',
    color: '#ffffff',
    hideTitle: false,
  }
)

const emit = defineEmits<{
  (e: 'update:color', value: string): void
  (e: 'update:hideTitle', value: boolean): void
  (e: 'change'): void
}>()

function onSelectColor(val: string) {
  emit('update:color', val)
  emit('change')
}

function onToggleHideTitle(e: Event) {
  if (!(e.target instanceof HTMLInputElement)) return
  emit('update:hideTitle', e.target.checked)
  emit('change')
}
</script>

<style scoped>
.button-appearance-card {
  display: flex;
  align-items: center;
  gap: 1.15rem;
  background: var(--input-bg-color);
  border: 1px solid var(--button-border-color);
  border-radius: var(--border-radius);
  padding: 0.75rem 0.95rem;
  min-width: 0;
}

.appearance-preview-col {
  display: flex;
  flex-direction: column;
  gap: 0.35rem;
  flex-shrink: 0;
}

.appearance-controls-col {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 0.55rem;
  min-width: 0;
}

.appearance-options-row {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 0.45rem 1rem;
  min-height: 28px;
}

.preview-label {
  font-size: 0.7rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  color: var(--text-color);
  opacity: 0.7;
  text-align: left;
}

.field-label {
  font-size: 0.72rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.04em;
  color: var(--text-color);
  opacity: 0.75;
}

.sound-button-preview-wrapper {
  display: flex;
  width: 100%;
}

.sound-button-preview-wrapper .sound-button {
  width: 88px;
  height: 80px;
  overflow: hidden;
  background-color: var(--button-color);
  color: var(--text-color);
  border-radius: var(--border-radius);
  background-size: cover;
  background-position: center;
  display: flex;
  justify-content: center;
  align-items: center;
  position: relative;
  isolation: isolate;
  padding: 0.25rem 0.5rem;
  text-align: center;
  border: none;
  box-shadow: none;
  cursor: default;
  user-select: none;
  transition: background 0.15s ease;
}

.sound-button-preview-wrapper .button-title {
  font-size: 0.8rem;
  font-weight: bold;
  text-wrap: pretty;
  line-height: 1.1;
  max-width: 100%;
  overflow: hidden;
  display: -webkit-box;
  line-clamp: 3;
  -webkit-box-orient: vertical;
  word-break: break-word;
}

.sound-button-preview-wrapper .sound-button.has-image .button-title {
  color: var(--overlay-text-bright);
  --opacity: 0.3;
  text-shadow:
    0px 0px 8px rgba(0, 0, 0, var(--opacity)),
    4px 4px 8px rgba(0, 0, 0, var(--opacity)),
    4px -4px 8px rgba(0, 0, 0, var(--opacity)),
    -4px 4px 8px rgba(0, 0, 0, var(--opacity)),
    -4px -4px 8px rgba(0, 0, 0, var(--opacity));
}

.color-section {
  display: flex;
  flex-direction: column;
  gap: 0.35rem;
  text-align: left;
}

.color-palette {
  display: flex;
  flex-wrap: wrap;
  gap: 0.45rem;
  align-items: center;
}

.color-swatch {
  width: 22px;
  height: 22px;
  border-radius: 50%;
  border: 2px solid transparent;
  cursor: pointer;
  transition:
    transform 0.15s,
    border-color 0.15s;
  padding: 0;
  outline: none;
}

.color-swatch:hover {
  transform: scale(1.15);
}

.color-swatch:focus-visible {
  outline: 2px solid var(--active-color);
  outline-offset: 2px;
  transform: scale(1.15);
}

.color-swatch.selected {
  border-color: #fff;
  transform: scale(1.2);
  box-shadow: 0 0 6px rgba(255, 255, 255, 0.4);
}

.hide-title-checkbox {
  display: inline-flex;
  align-items: center;
  gap: 0.35rem;
  font-size: 0.72rem;
  color: var(--text-color);
  cursor: pointer;
  user-select: none;
  font-weight: 500;
  flex-shrink: 0;
}

.hide-title-checkbox input[type='checkbox'] {
  accent-color: var(--primary-color);
  width: 13px;
  height: 13px;
  cursor: pointer;
}

.nowrap {
  white-space: nowrap;
}
</style>
