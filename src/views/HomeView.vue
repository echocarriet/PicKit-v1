<script setup>
import { computed, ref, watch } from 'vue'

const FORMAT_OPTIONS = [
  { label: 'JPEG', value: 'image/jpeg', ext: 'jpg' },
  { label: 'PNG', value: 'image/png', ext: 'png' },
]

const RATIO_OPTIONS = [
  { label: '原始尺寸', value: 'original' },
  { label: '9:16', value: '9:16' },
  { label: '3:4', value: '3:4' },
  { label: '4:5', value: '4:5' },
  { label: '1:1', value: '1:1' },
]

const imageFile = ref(null)
const imageBitmap = ref(null)
const ratio = ref('original')
const cornerPercent = ref(0)
const outputFormat = ref('image/jpeg')
const processedBlob = ref(null)
const previewUrl = ref('')
const isProcessing = ref(false)
const errorMessage = ref('')
const cropOffsetX = ref(0)
const cropOffsetY = ref(0)
const isDraggingCrop = ref(false)
const dragStartX = ref(0)
const dragStartY = ref(0)
const dragStartOffsetX = ref(0)
const dragStartOffsetY = ref(0)
let compressTaskId = 0

const isPngRecommended = computed(() => cornerPercent.value > 0)

const originalSizeText = computed(() => formatBytes(imageFile.value?.size ?? 0))
const compressedSizeText = computed(() => formatBytes(processedBlob.value?.size ?? 0))

const savedBytes = computed(() => {
  if (!imageFile.value || !processedBlob.value) return 0
  return Math.max(imageFile.value.size - processedBlob.value.size, 0)
})

const savedPercent = computed(() => {
  if (!imageFile.value || imageFile.value.size === 0) return 0
  return Math.round((savedBytes.value / imageFile.value.size) * 100)
})

const saveSummaryText = computed(() => {
  if (!processedBlob.value) return '--'
  return `已節省 ${formatBytes(savedBytes.value)} (${savedPercent.value}%)`
})

const fileNameBase = computed(() => {
  if (!imageFile.value?.name) return 'photo'
  const lastDot = imageFile.value.name.lastIndexOf('.')
  return lastDot > 0 ? imageFile.value.name.slice(0, lastDot) : imageFile.value.name
})

function formatBytes(bytes) {
  if (!bytes) return '0 B'
  const units = ['B', 'KB', 'MB', 'GB']
  let value = bytes
  let idx = 0
  while (value >= 1024 && idx < units.length - 1) {
    value /= 1024
    idx += 1
  }
  return `${value.toFixed(value >= 10 || idx === 0 ? 0 : 1)} ${units[idx]}`
}

function parseRatio(value) {
  const [w, h] = value.split(':').map(Number)
  return w / h
}

function getCropRect(width, height, ratioValue) {
  if (ratioValue === 'original') {
    return { sx: 0, sy: 0, sw: width, sh: height, tw: width, th: height }
  }

  const targetRatio = parseRatio(ratioValue)
  const srcRatio = width / height

  let sw = width
  let sh = height

  if (srcRatio > targetRatio) {
    sw = height * targetRatio
  } else {
    sh = width / targetRatio
  }

  const maxOffsetX = Math.max((width - sw) / 2, 0)
  const maxOffsetY = Math.max((height - sh) / 2, 0)
  const sx = (width - sw) / 2 + maxOffsetX * cropOffsetX.value
  const sy = (height - sh) / 2 + maxOffsetY * cropOffsetY.value

  return {
    sx,
    sy,
    sw,
    sh,
    tw: Math.round(sw),
    th: Math.round(sh),
  }
}

async function onPickFile(event) {
  const file = event.target.files?.[0]
  if (!file) return

  errorMessage.value = ''
  processedBlob.value = null
  if (previewUrl.value) {
    URL.revokeObjectURL(previewUrl.value)
    previewUrl.value = ''
  }

  try {
    imageFile.value = file
    imageBitmap.value = await createImageBitmap(file)
    cornerPercent.value = 0
    outputFormat.value = 'image/jpeg'
    cropOffsetX.value = 0
    cropOffsetY.value = 0
    await compressImage()
  } catch (error) {
    errorMessage.value = '讀取圖片失敗，請換一張再試。'
    imageFile.value = null
    imageBitmap.value = null
  }
}

function startCropDrag(event) {
  if (!imageBitmap.value || ratio.value === 'original') return
  event.currentTarget?.setPointerCapture?.(event.pointerId)
  isDraggingCrop.value = true
  dragStartX.value = event.clientX
  dragStartY.value = event.clientY
  dragStartOffsetX.value = cropOffsetX.value
  dragStartOffsetY.value = cropOffsetY.value
}

function onCropDrag(event) {
  if (!isDraggingCrop.value || !imageBitmap.value || ratio.value === 'original') return
  const dx = event.clientX - dragStartX.value
  const dy = event.clientY - dragStartY.value

  const scale = 240
  cropOffsetX.value = Math.max(-1, Math.min(1, dragStartOffsetX.value - dx / scale))
  cropOffsetY.value = Math.max(-1, Math.min(1, dragStartOffsetY.value - dy / scale))
}

function stopCropDrag() {
  isDraggingCrop.value = false
}

function syncDefaultFormat() {
  if (cornerPercent.value > 0 && outputFormat.value !== 'image/png') {
    outputFormat.value = 'image/png'
  }
  if (cornerPercent.value === 0 && outputFormat.value === 'image/png') {
    outputFormat.value = 'image/jpeg'
  }
}

async function compressImage() {
  if (!imageBitmap.value || !imageFile.value) return

  const taskId = ++compressTaskId
  errorMessage.value = ''
  isProcessing.value = true

  try {
    const { width, height } = imageBitmap.value
    const { sx, sy, sw, sh, tw, th } = getCropRect(width, height, ratio.value)

    const canvas = document.createElement('canvas')
    canvas.width = tw
    canvas.height = th

    const ctx = canvas.getContext('2d', { alpha: true })
    if (!ctx) throw new Error('Canvas not available')

    const radiusPx = (Math.min(tw, th) / 2) * (cornerPercent.value / 100)

    if (radiusPx > 0) {
      ctx.beginPath()
      const r = Math.min(radiusPx, tw / 2, th / 2)
      ctx.moveTo(r, 0)
      ctx.lineTo(tw - r, 0)
      ctx.quadraticCurveTo(tw, 0, tw, r)
      ctx.lineTo(tw, th - r)
      ctx.quadraticCurveTo(tw, th, tw - r, th)
      ctx.lineTo(r, th)
      ctx.quadraticCurveTo(0, th, 0, th - r)
      ctx.lineTo(0, r)
      ctx.quadraticCurveTo(0, 0, r, 0)
      ctx.closePath()
      ctx.clip()
    } else if (outputFormat.value === 'image/jpeg') {
      ctx.fillStyle = '#ffffff'
      ctx.fillRect(0, 0, tw, th)
    }

    ctx.drawImage(imageBitmap.value, sx, sy, sw, sh, 0, 0, tw, th)

    const quality = outputFormat.value === 'image/jpeg' ? 0.72 : undefined

    const blob = await new Promise((resolve, reject) => {
      canvas.toBlob(
        (result) => {
          if (result) {
            resolve(result)
          } else {
            reject(new Error('toBlob failed'))
          }
        },
        outputFormat.value,
        quality,
      )
    })

    if (taskId !== compressTaskId) return
    processedBlob.value = blob

    if (previewUrl.value) URL.revokeObjectURL(previewUrl.value)
    previewUrl.value = URL.createObjectURL(blob)
  } catch (error) {
    if (taskId === compressTaskId) {
      errorMessage.value = '壓縮失敗，請稍後再試。'
    }
  } finally {
    if (taskId === compressTaskId) {
      isProcessing.value = false
    }
  }
}

function getOutputFileName() {
  const ext = FORMAT_OPTIONS.find((option) => option.value === outputFormat.value)?.ext ?? 'jpg'
  return `${fileNameBase.value}-compressed.${ext}`
}

function fallbackDownload() {
  if (!processedBlob.value) return

  const url = URL.createObjectURL(processedBlob.value)
  const a = document.createElement('a')
  a.href = url
  a.download = getOutputFileName()
  a.click()
  setTimeout(() => URL.revokeObjectURL(url), 500)
}

async function saveToDevice() {
  if (!processedBlob.value) return

  const fileName = getOutputFileName()

  if ('showSaveFilePicker' in window) {
    try {
      const acceptedExtensions = outputFormat.value === 'image/png' ? ['.png'] : ['.jpg', '.jpeg']
      const handle = await window.showSaveFilePicker({
        suggestedName: fileName,
        types: [
          {
            description: outputFormat.value === 'image/png' ? 'PNG Image' : 'JPEG Image',
            accept: {
              [outputFormat.value]: acceptedExtensions,
            },
          },
        ],
      })
      const writable = await handle.createWritable()
      await writable.write(processedBlob.value)
      await writable.close()
      return
    } catch (error) {
      if (error?.name === 'AbortError') return
    }
  }

  fallbackDownload()
}

async function shareImage() {
  if (!processedBlob.value) return

  const file = new File([processedBlob.value], getOutputFileName(), {
    type: outputFormat.value,
  })

  try {
    if (navigator.canShare?.({ files: [file] }) && navigator.share) {
      await navigator.share({
        files: [file],
        title: '壓縮後照片',
        text: `已節省 ${formatBytes(savedBytes.value)}`,
      })
      return
    }
  } catch (error) {
    if (error?.name === 'AbortError') return
  }

  fallbackDownload()
}

watch([ratio, cornerPercent, outputFormat], async () => {
  if (!imageFile.value || !imageBitmap.value) return
  await compressImage()
})

watch([cropOffsetX, cropOffsetY], async () => {
  if (!imageFile.value || !imageBitmap.value) return
  await compressImage()
})
</script>

<template>
  <section class="flex w-full max-w-xl flex-col gap-4">
    <header class="flex flex-col gap-1">
      <h2 class="text-2xl font-semibold text-slate-900">照片壓縮工具</h2>
      <p class="text-sm text-slate-600">
        手機端 PWA：高壓縮率、低畫質損耗，壓縮後可下載或直接分享。
      </p>
    </header>

    <div class="space-y-4 rounded-2xl border border-slate-200 bg-white p-4 shadow-sm">
      <label class="block text-sm font-medium text-slate-700" for="fileInput"
        >上傳 / 選擇照片</label
      >
      <input
        id="fileInput"
        type="file"
        accept="image/*"
        class="block w-full text-sm text-slate-700 file:mr-3 file:rounded-md file:border-0 file:bg-slate-100 file:px-3 file:py-2 file:text-sm file:font-medium"
        @change="onPickFile"
      />

      <div v-if="imageFile" class="grid grid-cols-1 gap-4">
        <div>
          <p class="mb-2 text-sm font-medium text-slate-700">尺寸比例</p>
          <div class="grid grid-cols-3 gap-2">
            <button
              v-for="option in RATIO_OPTIONS"
              :key="option.value"
              type="button"
              class="rounded-lg border px-2 py-2 text-sm"
              :class="
                ratio === option.value
                  ? 'border-sky-600 bg-sky-50 text-sky-700'
                  : 'border-slate-300 bg-white text-slate-700'
              "
              @click="ratio = option.value"
            >
              {{ option.label }}
            </button>
          </div>
        </div>

        <div>
          <label class="mb-2 block text-sm font-medium text-slate-700" for="cornerRange">
            圓角：{{ cornerPercent }}%
          </label>
          <input
            id="cornerRange"
            v-model.number="cornerPercent"
            class="w-full"
            type="range"
            min="0"
            max="100"
            step="1"
            @input="syncDefaultFormat"
          />
          <p class="mt-2 text-xs text-slate-500">
            {{
              isPngRecommended
                ? '已切換預設 PNG。PNG 保畫質與透明，但檔案通常較大；追求更小檔案請用 JPEG'
                : '圓角=0% 預設 JPEG（可選 PNG）'
            }}
          </p>
        </div>

        <div>
          <label class="mb-2 block text-sm font-medium text-slate-700" for="formatSelect"
            >輸出格式</label
          >
          <select
            id="formatSelect"
            v-model="outputFormat"
            class="w-full rounded-lg border border-slate-300 bg-white px-3 py-2 text-sm text-slate-800"
          >
            <option v-for="option in FORMAT_OPTIONS" :key="option.value" :value="option.value">
              {{ option.label }}
            </option>
          </select>
        </div>

        <button
          type="button"
          class="w-full rounded-lg bg-sky-600 px-4 py-3 text-sm font-medium text-white disabled:cursor-not-allowed disabled:bg-slate-400"
          :disabled="isProcessing"
          @click="compressImage"
        >
          {{ isProcessing ? '壓縮中...' : '開始壓縮' }}
        </button>
      </div>

      <p v-if="errorMessage" class="text-sm text-rose-600">{{ errorMessage }}</p>
    </div>

    <div
      v-if="processedBlob"
      class="flex flex-col gap-2 rounded-2xl border border-slate-200 bg-white p-4 shadow-sm"
    >
      <p class="text-sm text-slate-600">
        原始：{{ originalSizeText }} / 壓縮後：{{ compressedSizeText }}
      </p>
      <p class="text-base font-semibold text-emerald-700">{{ saveSummaryText }}</p>

      <div v-if="previewUrl" class="flex flex-col gap-3">
        <img
          :src="previewUrl"
          alt="rounded preview"
          class="w-full touch-none border border-slate-200 object-contain"
          :class="cornerPercent > 0 ? 'rounded-xl' : 'rounded-none'"
          @pointerdown="startCropDrag"
          @pointermove="onCropDrag"
          @pointerup="stopCropDrag"
          @pointercancel="stopCropDrag"
          @pointerleave="stopCropDrag"
        />
        <p v-if="ratio !== 'original'" class="text-xs text-slate-500">
          可在預覽圖拖曳，調整裁切位置。
        </p>
      </div>

      <div class="grid grid-cols-2 gap-2">
        <button
          type="button"
          class="rounded-lg border border-slate-300 px-3 py-2 text-sm font-medium text-slate-700"
          @click="saveToDevice"
        >
          下載新檔
        </button>
        <button
          type="button"
          class="rounded-lg bg-slate-900 px-3 py-2 text-sm font-medium text-white"
          @click="shareImage"
        >
          分享
        </button>
      </div>
    </div>
  </section>
</template>
