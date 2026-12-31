<template>
  <div class="clip-panel-root">
    <div class="clip-panel-body">
      <!-- Section 1: Media Preview (Left) + Details (Right) -->
      <div class="modal-top-grid">
        <!-- Left Column: Thumbnail & Frame Capture -->
        <div class="modal-col-left">
          <div class="thumbnail-wrapper" :class="{ 'is-short': isShortVideo }">
            <img v-if="thumbnailUrl" :src="thumbnailUrl" alt="Video thumbnail" class="video-thumbnail" />
            <div v-else class="thumbnail-placeholder">
              <svg class="w-8 h-8 text-zinc-500" viewBox="0 0 24 24" fill="currentColor">
                <path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm-2 14.5v-9l6 4.5-6 4.5z" />
              </svg>
            </div>
            <div class="thumbnail-badge" v-if="videoDurationFormatted">
              {{ videoDurationFormatted }}
            </div>
            <div v-if="!props.isAudioOnly && isCapturingFrame" class="thumbnail-spinner" title="Capturing frame...">
              <svg class="w-4 h-4 animate-spin" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <circle cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4" class="opacity-25"></circle>
                <path fill="currentColor" d="M4 12a8 8 0 018-8v8H4z" class="opacity-75"></path>
              </svg>
            </div>
          </div>

          <!-- Video Timeline Frame Scrubber -->
          <div v-if="!props.isAudioOnly && maxVideoDuration > 0" class="frame-scrubber-box">
            <div class="frame-scrubber-header">
              <span class="frame-scrubber-label">Scrub Video Frame</span>
              <input
                v-if="isEditingFrameTime"
                ref="frameTimeInputRef"
                type="text"
                v-model="frameTimeInputValue"
                @keydown="onFrameTimeKeydown"
                @blur="commitFrameTimeInput"
                class="frame-scrubber-time-input"
                title="Enter to apply, Esc to cancel (Up/Down: ±0.1s, Shift+Up/Down: ±1s)"
                placeholder="0:00.0" />
              <button
                v-else
                type="button"
                class="frame-scrubber-time-btn"
                @click="openFrameTimeInput"
                title="Click to type a timestamp (Up/Down: ±0.1s, Shift+Up/Down: ±1s)">
                {{ formatScrubTime(frameScrubTime) }}
              </button>
            </div>
            <input
              type="range"
              min="0"
              :max="maxVideoDuration"
              step="0.05"
              v-model.number="frameScrubTime"
              @input="onFrameScrubInput"
              @change="onFrameScrubCommit"
              @keydown="onFrameSliderKeydown"
              class="frame-scrubber-slider"
              title="Scrub video timeline (Arrows: ±0.05s, Shift+Arrows: ±1s, Home/End: Start/End)" />
          </div>

          <!-- Thumbnail Option Checkbox -->
          <label class="thumbnail-checkbox">
            <input type="checkbox" v-model="useThumbnailAsIcon" />
            <span>Use image as icon</span>
          </label>
        </div>

        <!-- Right Column: Sound Title & Tags -->
        <div class="modal-col-right">
          <!-- Sound Title -->
          <div class="field-group">
            <label class="field-label" for="clip-sound-title">Sound Title</label>
            <input
              id="clip-sound-title"
              type="text"
              class="field-input"
              v-model="clipTitle"
              placeholder="Enter title for soundboard button" />
          </div>

          <!-- Tags -->
          <div class="field-group">
            <label class="field-label" for="clip-sound-tags" @click="tagInputRef && tagInputRef.textInputRef?.focus()"
              >Tags</label
            >
            <TagInput
              ref="tagInputRef"
              id="clip-sound-tags"
              v-model="clipTags"
              placeholder="Tags are used for searching" />
          </div>
        </div>
      </div>

      <!-- Section 3: Button Appearance Card: Preview + Color + Hide Title -->
      <ButtonAppearanceEditor
        :title="clipTitle"
        :image-url="useThumbnailAsIcon ? thumbnailUrl : ''"
        v-model:color="selectedColor"
        v-model:hide-title="hideTitle" />
    </div>

    <!-- Section 4: Action Footer -->
    <div class="clip-panel-footer">
      <div class="progress-info" v-if="isProcessing">
        <span class="progress-text">{{ progressStatusText }}</span>
        <div class="progress-bar-bg">
          <div class="progress-bar-fill" :style="{ width: `${progressPercent}%` }"></div>
        </div>
      </div>

      <div class="footer-buttons">
        <!-- When audio is preloading/loading: interactive progress bar button -->
        <div v-if="isLoadingAudio" class="btn-preload-progress" title="Preloading audio from YouTube in background...">
          <div class="btn-preload-fill" :style="{ width: `${audioLoadProgress}%` }"></div>
          <div class="btn-preload-content">
            <svg class="w-4 h-4 animate-spin text-emerald-400" viewBox="0 0 24 24" fill="none" stroke="currentColor">
              <circle cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4" class="opacity-25"></circle>
              <path fill="currentColor" d="M4 12a8 8 0 018-8v8H4z" class="opacity-75"></path>
            </svg>
            <span class="btn-preload-text">{{ audioLoadStatus || `Loading Audio: ${audioLoadProgress}%` }}</span>
          </div>
        </div>

        <!-- Ready: Send to Pulse Back Studio button -->
        <button
          v-else
          type="button"
          class="btn-add-sound"
          :disabled="isProcessing || !clipTitle.trim()"
          @click="saveSound">
          <svg
            v-if="!isProcessing"
            class="w-4 h-4"
            viewBox="0 0 24 24"
            fill="none"
            stroke="currentColor"
            stroke-width="2.5">
            <path d="M5 12h14M12 5l7 7-7 7" />
          </svg>
          <svg
            v-else
            class="w-4 h-4 animate-spin"
            viewBox="0 0 24 24"
            fill="none"
            stroke="currentColor"
            stroke-width="2">
            <circle cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4" class="opacity-25"></circle>
            <path fill="currentColor" d="M4 12a8 8 0 018-8v8H4z" class="opacity-75"></path>
          </svg>
          <span>{{ isProcessing ? progressStatusText || 'Sending to Studio...' : 'Send to Pulse Back Studio' }}</span>
        </button>
        <button type="button" class="btn-cancel" :disabled="isProcessing" @click="handleCancel">Cancel</button>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed, nextTick, ref, watch } from 'vue'
import { useSettingsStore } from '../store/settings'
import { usePulseBackStore } from '../store/pulseBack'
import { TagInputRef } from './BaseComponents/TagInputTypes'
import TagInput from './BaseComponents/TagInput.vue'
import ButtonAppearanceEditor from './ButtonAppearanceEditor.vue'
import { encodeWAV } from '../services/pulseBackBuffer'

interface Props {
  audioBuffer?: AudioBuffer | null
  audioDuration?: number
  videoTotalDuration?: number | null
  isLoadingAudio?: boolean
  audioLoadProgress?: number
  audioLoadStatus?: string
  audioLoadError?: string
  thumbnailUrl?: string
  isShortVideo?: boolean
  videoDurationFormatted?: string
  isCapturingFrame?: boolean
  activeVideoTitle?: string
  currentUrl?: string
  videoId?: string | null
  isAudioOnly?: boolean
  isOpen?: boolean
}

const props = withDefaults(defineProps<Props>(), {
  audioBuffer: null,
  audioDuration: 0,
  videoTotalDuration: null,
  isLoadingAudio: false,
  audioLoadProgress: 0,
  audioLoadStatus: '',
  audioLoadError: '',
  thumbnailUrl: '',
  isShortVideo: false,
  videoDurationFormatted: '',
  isCapturingFrame: false,
  activeVideoTitle: '',
  currentUrl: '',
  videoId: null,
  isAudioOnly: false,
  isOpen: false,
})

const emit = defineEmits<{
  (e: 'seekCaptureFrame', sec: number): void
  (e: 'close'): void
  (e: 'retryAudio'): void
}>()

const settingsStore = useSettingsStore()
const pulseBackStore = usePulseBackStore()

// Form / Appearance state
const clipTitle = ref('')
const clipTags = ref<string[]>([])
const tagInputRef = ref<TagInputRef | null>(null)
const useThumbnailAsIcon = ref(true)
const selectedColor = ref('#ffffff')
const hideTitle = ref(false)

// Video Frame Scrubber state
const frameScrubTime = ref(0)
const isEditingFrameTime = ref(false)
const frameTimeInputValue = ref('')
const frameTimeInputRef = ref<HTMLInputElement | null>(null)
const maxVideoDuration = computed(() => Math.max(0, props.videoTotalDuration || props.audioDuration || 0))
let frameScrubTimer: ReturnType<typeof setTimeout> | null = null

function parseTimestamp(str: string): number | null {
  const cleaned = str.trim()
  if (!cleaned) return null
  if (cleaned.includes(':')) {
    const parts = cleaned.split(':')
    if (parts.length === 2) {
      const m = parseFloat(parts[0])
      const s = parseFloat(parts[1])
      if (!Number.isNaN(m) && !Number.isNaN(s) && m >= 0 && s >= 0) {
        return m * 60 + s
      }
    } else if (parts.length === 3) {
      const h = parseFloat(parts[0])
      const m = parseFloat(parts[1])
      const s = parseFloat(parts[2])
      if (!Number.isNaN(h) && !Number.isNaN(m) && !Number.isNaN(s) && h >= 0 && m >= 0 && s >= 0) {
        return h * 3600 + m * 60 + s
      }
    }
    return null
  }
  const num = parseFloat(cleaned)
  return !Number.isNaN(num) && num >= 0 ? num : null
}

function openFrameTimeInput() {
  frameTimeInputValue.value = formatScrubTime(frameScrubTime.value)
  isEditingFrameTime.value = true
  nextTick(() => {
    frameTimeInputRef.value?.focus()
    frameTimeInputRef.value?.select()
  })
}

function commitFrameTimeInput() {
  if (!isEditingFrameTime.value) return
  const parsed = parseTimestamp(frameTimeInputValue.value)
  isEditingFrameTime.value = false
  if (parsed !== null) {
    frameScrubTime.value = Math.max(0, Math.min(maxVideoDuration.value, parsed))
    onFrameScrubCommit()
  }
}

function onFrameTimeKeydown(e: KeyboardEvent) {
  if (e.key === 'Enter') {
    e.preventDefault()
    commitFrameTimeInput()
  } else if (e.key === 'Escape') {
    e.preventDefault()
    isEditingFrameTime.value = false
  } else if (e.key === 'ArrowUp' || e.key === 'ArrowDown') {
    e.preventDefault()
    const step = e.shiftKey ? 1 : 0.1
    const delta = e.key === 'ArrowUp' ? step : -step
    const current = parseTimestamp(frameTimeInputValue.value) ?? frameScrubTime.value
    const clamped = Math.max(0, Math.min(maxVideoDuration.value, current + delta))
    const next = Math.round(clamped * 100) / 100
    frameScrubTime.value = next
    frameTimeInputValue.value = formatScrubTime(next)
    onFrameScrubInput()
  }
}

function formatScrubTime(secs: number): string {
  if (!Number.isFinite(secs) || secs < 0) secs = 0
  const totalTenths = Math.round(secs * 10)
  const tenths = totalTenths % 10
  const totalSecs = Math.floor(totalTenths / 10)
  const m = Math.floor(totalSecs / 60)
  const s = totalSecs % 60
  return `${m}:${s.toString().padStart(2, '0')}.${tenths}`
}

function onFrameScrubInput() {
  if (frameScrubTimer) return
  frameScrubTimer = setTimeout(() => {
    frameScrubTimer = null
    emit('seekCaptureFrame', frameScrubTime.value)
  }, 120)
}

function onFrameScrubCommit() {
  if (frameScrubTimer) {
    clearTimeout(frameScrubTimer)
    frameScrubTimer = null
  }
  emit('seekCaptureFrame', frameScrubTime.value)
}

function onFrameSliderKeydown(e: KeyboardEvent) {
  if (!e.shiftKey) return
  if (e.key === 'ArrowRight' || e.key === 'ArrowUp' || e.key === 'ArrowLeft' || e.key === 'ArrowDown') {
    e.preventDefault()
    const delta = e.key === 'ArrowRight' || e.key === 'ArrowUp' ? 1 : -1
    const clamped = Math.max(0, Math.min(maxVideoDuration.value, frameScrubTime.value + delta))
    frameScrubTime.value = Math.round(clamped * 100) / 100
    onFrameScrubInput()
  }
}

// Saving state
const isProcessing = ref(false)
const progressStatusText = ref('')
const progressPercent = ref(0)

watch(
  () => props.isOpen,
  open => {
    if (open) {
      if (!clipTitle.value || clipTitle.value === 'YouTube Clip') {
        clipTitle.value = props.activeVideoTitle || 'YouTube Clip'
      }
      if (clipTags.value.length === 0) {
        const activeTags = settingsStore.quickTags.filter(t => t.active).map(t => t.label)
        clipTags.value = [...activeTags]
      }
    }
  },
  { immediate: true }
)

watch(
  () => props.activeVideoTitle,
  newTitle => {
    if (newTitle) {
      clipTitle.value = newTitle
    }
  }
)

function handleCancel() {
  if (isProcessing.value) return
  emit('close')
}

async function blobToDataUrl(blob: Blob): Promise<string> {
  return new Promise((resolve, reject) => {
    const reader = new FileReader()
    reader.onload = () => resolve(typeof reader.result === 'string' ? reader.result : '')
    reader.onerror = () => reject(reader.error)
    reader.readAsDataURL(blob)
  })
}

async function saveSound() {
  if (!clipTitle.value.trim() || isProcessing.value) return

  isProcessing.value = true
  progressPercent.value = 10
  progressStatusText.value = 'Preparing audio...'

  try {
    let audioBlob: Blob | null = null
    let extension = 'wav'
    let duration = Math.max(0, props.audioDuration || props.videoTotalDuration || 1)

    if (props.audioBuffer) {
      progressPercent.value = 35
      progressStatusText.value = 'Preparing audio for Pulse Back Studio...'
      const buf = props.audioBuffer
      const ch0 = buf.getChannelData(0)
      const ch1 = buf.numberOfChannels >= 2 ? buf.getChannelData(1) : undefined
      audioBlob = encodeWAV(ch0, buf.sampleRate, ch1)
      duration = buf.duration
      extension = 'wav'
    } else {
      progressStatusText.value = 'Downloading audio with yt-dlp...'
      const downloadOpts = {
        url: props.currentUrl,
      }
      const result = await window.electron?.ytDownloadClip(downloadOpts)
      if (!result || !result.success || !result.buffer) {
        throw new Error('Failed to extract audio from video')
      }
      audioBlob = new Blob([result.buffer], { type: result.mimeType || 'audio/mp4' })
      extension = result.extension || 'm4a'
    }

    if (!audioBlob) {
      throw new Error('Failed to create audio clip file')
    }

    progressPercent.value = 75
    progressStatusText.value = 'Sending to Pulse Back Studio...'

    let imageDataUrl: string | undefined = undefined
    if (useThumbnailAsIcon.value && props.thumbnailUrl) {
      try {
        if (props.thumbnailUrl.startsWith('data:')) {
          imageDataUrl = props.thumbnailUrl
        } else {
          const imgBuffer = await window.electron?.ytFetchImage(props.thumbnailUrl)
          if (imgBuffer) {
            const imgBlob = new Blob([imgBuffer], { type: 'image/jpeg' })
            const dataUrl = await blobToDataUrl(imgBlob)
            if (dataUrl) imageDataUrl = dataUrl
          }
        }
      } catch (imgErr) {
        console.warn('Could not fetch thumbnail image:', imgErr)
      }
    }

    const tags = (clipTags.value || []).map(t => t.trim()).filter(Boolean)

    await pulseBackStore.importYouTubeClip({
      title: clipTitle.value.trim(),
      audioBlob,
      duration,
      tags,
      color: selectedColor.value,
      hideTitle: hideTitle.value,
      imageDataUrl,
      extension,
    })

    progressPercent.value = 100
    progressStatusText.value = 'Sent!'

    emit('close')
  } catch (err: any) {
    console.error('YouTube clip export error:', err)
    alert(`Failed to send clip to Pulse Back Studio: ${err?.message || err}`)
  } finally {
    isProcessing.value = false
  }
}

function stopAudio() {}

function setClipTitle(title: string) {
  clipTitle.value = title
}

defineExpose({
  stopAudio,
  setClipTitle,
})
</script>

<style scoped>
.clip-panel-root {
  display: flex;
  flex-direction: column;
  height: 100%;
  width: 100%;
  min-height: 0;
  background: var(--surface-panel);
  overflow: hidden;
  text-align: left;
}

/* Panel Body */
.clip-panel-body {
  flex: 1 1 0px;
  min-height: 0;
  display: flex;
  flex-direction: column;
  gap: 1rem;
  padding: 1rem 1.25rem;
  overflow-y: auto;
  max-width: 960px;
  width: 100%;
  margin: 0 auto;
}

/* Media Preview & Details Grid */
.modal-top-grid {
  display: flex;
  gap: 1.25rem;
  align-items: flex-start;
  width: 100%;
}

.modal-col-left {
  width: 230px;
  flex-shrink: 0;
  display: flex;
  flex-direction: column;
  gap: 0.6rem;
}

.thumbnail-wrapper {
  position: relative;
  width: 100%;
  aspect-ratio: 16 / 9;
  background: var(--surface-base);
  border-radius: 0.5rem;
  overflow: hidden;
  border: 1px solid var(--border-subtle);
  display: flex;
  align-items: center;
  justify-content: center;
  transition:
    aspect-ratio 0.2s ease,
    max-height 0.2s ease;
}

.thumbnail-wrapper.is-short {
  aspect-ratio: 9 / 14;
  max-height: 200px;
  margin: 0 auto;
}

.thumbnail-spinner {
  position: absolute;
  top: 0.4rem;
  left: 0.4rem;
  display: flex;
  align-items: center;
  justify-content: center;
  width: 24px;
  height: 24px;
  background: var(--overlay-dark);
  backdrop-filter: blur(4px);
  color: var(--primary-color-gradient-light);
  border-radius: 0.35rem;
  z-index: 2;
  pointer-events: none;
}

.video-thumbnail {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}

.thumbnail-placeholder {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 100%;
  height: 100%;
}

.thumbnail-badge {
  position: absolute;
  bottom: 0.3rem;
  right: 0.3rem;
  background: var(--overlay-darker);
  color: var(--overlay-text-bright);
  font-size: 0.68rem;
  font-weight: 600;
  padding: 0.1rem 0.35rem;
  border-radius: 0.25rem;
}

.thumbnail-checkbox {
  display: flex !important;
  justify-content: flex-start !important;
  align-items: center !important;
  gap: 0.45rem !important;
  font-size: 0.75rem;
  color: var(--text-color);
  cursor: pointer;
  margin: 0 !important;
  padding: 0 !important;
  text-align: left;
}

.thumbnail-checkbox input[type='checkbox'] {
  cursor: pointer;
}

.frame-scrubber-box {
  display: flex;
  flex-direction: column;
  gap: 0.3rem;
  padding: 0.45rem 0.55rem;
  background: var(--overlay-subtle);
  border: 1px solid var(--border-subtle);
  border-radius: 0.4rem;
}

.frame-scrubber-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 0.4rem;
}

.frame-scrubber-label {
  font-size: 0.7rem;
  font-weight: 600;
  color: var(--text-muted);
}

.frame-scrubber-time-btn {
  font-size: 0.7rem;
  font-family: monospace;
  color: var(--primary-color-gradient-light);
  background: var(--primary-tint-subtle);
  border: 1px solid rgba(52, 211, 153, 0.25);
  border-radius: 0.25rem;
  padding: 0.08rem 0.35rem;
  cursor: pointer;
  transition: all 0.15s ease;
}

.frame-scrubber-time-btn:hover {
  background: var(--primary-tint);
  border-color: rgba(52, 211, 153, 0.5);
}

.frame-scrubber-time-input {
  width: 64px;
  font-size: 0.7rem;
  font-family: monospace;
  color: var(--text-primary);
  background: var(--input-bg-color);
  border: 1px solid var(--primary-color-gradient-light);
  border-radius: 0.25rem;
  padding: 0.08rem 0.3rem;
  text-align: right;
  outline: none;
}

.frame-scrubber-slider {
  width: 100%;
  cursor: pointer;
  accent-color: var(--primary-color);
}

.frame-sync-btn {
  align-self: flex-start;
  padding: 0.18rem 0.45rem;
  font-size: 0.68rem;
  font-weight: 600;
  border-radius: 0.3rem;
  background: var(--overlay-hover);
  border: 1px solid var(--border-subtle);
  color: var(--text-color);
  cursor: pointer;
}

.frame-sync-btn:hover {
  background: var(--overlay-active);
  color: var(--text-primary);
}

/* Right Column: Sound Title & Tags */
.modal-col-right {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 0.65rem;
  min-width: 0;
  text-align: left;
}

.field-group {
  display: flex;
  flex-direction: column;
  gap: 0.3rem;
  text-align: left;
}

.field-label {
  font-size: 0.72rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  color: var(--text-muted);
  text-align: left;
  display: block;
  margin: 0;
  padding: 0;
}

.field-input {
  width: 100%;
  background: var(--input-bg-color);
  border: 1px solid var(--border-strong);
  border-radius: var(--border-radius);
  padding: 0.45rem 0.65rem;
  font-size: 0.85rem;
  color: var(--text-primary);
  outline: none;
  transition:
    border-color 0.15s,
    box-shadow 0.15s;
}

.field-input:focus {
  border-color: var(--primary-color);
  box-shadow: 0 0 0 2px rgba(35, 164, 89, 0.2);
}

.field-group :deep(.tag-input) {
  background: var(--input-bg-color);
  border: 1px solid var(--border-strong);
  border-radius: var(--border-radius);
  min-height: 38px;
  padding: 0.25rem 0.45rem;
  transition:
    border-color 0.15s,
    box-shadow 0.15s;
}

.field-group :deep(.tag-input:focus-within) {
  border-color: var(--primary-color);
  box-shadow: 0 0 0 2px rgba(35, 164, 89, 0.2);
  outline: none;
}

/* Action Footer */
.clip-panel-footer {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
  padding: 0.75rem 1.25rem;
  background: var(--top-toolbar-color);
  border-top: 1px solid rgba(255, 255, 255, 0.08);
  flex-shrink: 0;
}

.progress-info {
  display: flex;
  flex-direction: column;
  gap: 0.3rem;
}

.progress-text {
  font-size: 0.78rem;
  color: var(--text-color);
}

.progress-bar-bg {
  width: 100%;
  height: 4px;
  background: var(--overlay-hover);
  border-radius: 2px;
  overflow: hidden;
}

.progress-bar-fill {
  height: 100%;
  background: var(--primary-color);
  transition: width 0.25s ease;
}

.footer-buttons {
  display: flex;
  justify-content: flex-end;
  align-items: center;
  gap: 0.75rem;
}

.btn-cancel {
  background: var(--surface-elevated);
  border: 1px solid var(--border-strong);
  border-radius: var(--border-radius);
  color: var(--text-primary);
  font-size: 0.85rem;
  font-weight: 500;
  padding: 0.45rem 1rem;
  cursor: pointer;
  transition: all 0.15s;
}

.btn-cancel:hover:not(:disabled) {
  background: var(--surface-hover);
  color: var(--text-primary);
}

.btn-cancel:focus-visible:not(:disabled) {
  outline: 2px solid var(--active-color);
  outline-offset: 2px;
  background: var(--surface-hover);
  color: var(--text-primary);
}

.btn-add-sound {
  display: flex;
  align-items: center;
  gap: 0.45rem;
  background: var(--primary-color);
  border: none;
  border-radius: var(--border-radius);
  color: var(--button-text);
  font-size: 0.85rem;
  font-weight: 600;
  padding: 0.45rem 1.15rem;
  cursor: pointer;
  transition: all 0.15s;
  box-shadow: 0 2px 8px rgba(35, 164, 89, 0.35);
}

.btn-add-sound:hover:not(:disabled) {
  background: var(--primary-hover);
  box-shadow: 0 2px 12px rgba(35, 164, 89, 0.55);
}

.btn-add-sound:focus-visible:not(:disabled) {
  outline: 2px solid var(--active-color);
  outline-offset: 2px;
  background: var(--primary-hover);
  box-shadow: 0 2px 14px rgba(35, 164, 89, 0.65);
}

.btn-add-sound:disabled {
  opacity: 0.4;
  cursor: not-allowed;
}

.btn-preload-progress {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  min-width: 14rem;
  height: 2.25rem;
  border-radius: 0.45rem;
  background: var(--overlay-subtle);
  border: 1px solid rgba(16, 185, 129, 0.35);
  overflow: hidden;
  user-select: none;
}

.btn-preload-fill {
  position: absolute;
  top: 0;
  bottom: 0;
  left: 0;
  background: linear-gradient(90deg, rgba(16, 185, 129, 0.25), rgba(35, 164, 89, 0.5));
  transition: width 0.25s ease;
  pointer-events: none;
}

.btn-preload-content {
  position: relative;
  z-index: 1;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0 0.85rem;
  color: var(--accent-text-color);
  font-size: 0.82rem;
  font-weight: 600;
  text-shadow: 0 1px 2px rgba(0, 0, 0, 0.8);
  white-space: nowrap;
}

.btn-preload-text {
  max-width: 15rem;
  overflow: hidden;
  text-overflow: ellipsis;
}
</style>
