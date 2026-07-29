<script setup>
import { computed, nextTick, onBeforeUnmount, ref } from 'vue'

const fileInput = ref(null)
const video = ref(null)
const file = ref(null)
const videoUrl = ref('')
const duration = ref(0)
const naturalWidth = ref(0)
const naturalHeight = ref(0)
const fps = ref(10)
const quality = ref(82)
const outputWidth = ref(0)
const baseName = ref('gorsel-adi')
const frames = ref([])
const progress = ref(0)
const processing = ref(false)
const message = ref('')
const isDragging = ref(false)
let cancelled = false

const frameCount = computed(() => Math.max(1, Math.floor(duration.value * fps.value)))
const outputHeight = computed(() => {
  if (!naturalWidth.value || !naturalHeight.value || !outputWidth.value) return naturalHeight.value
  return Math.round((outputWidth.value / naturalWidth.value) * naturalHeight.value)
})
const fileSize = computed(() => formatBytes(file.value?.size || 0))
const totalSize = computed(() => frames.value.reduce((sum, frame) => sum + frame.blob.size, 0))
const canConvert = computed(() => file.value && !processing.value && frameCount.value <= 1000)

function formatBytes(bytes) {
  if (!bytes) return '0 KB'
  const units = ['B', 'KB', 'MB', 'GB']
  const index = Math.min(Math.floor(Math.log(bytes) / Math.log(1024)), units.length - 1)
  return `${(bytes / 1024 ** index).toFixed(index ? 1 : 0)} ${units[index]}`
}

function formatTime(seconds) {
  const minutes = Math.floor(seconds / 60)
  const rest = Math.floor(seconds % 60)
  return `${minutes}:${rest.toString().padStart(2, '0')}`
}

function safeName(value) {
  return (value || 'gorsel-adi')
    .trim()
    .toLocaleLowerCase('tr-TR')
    .replace(/[çÇ]/g, 'c')
    .replace(/[ğ�?]/g, 'g')
    .replace(/[ıİ]/g, 'i')
    .replace(/[öÖ]/g, 'o')
    .replace(/[ş�?]/g, 's')
    .replace(/[üÜ]/g, 'u')
    .replace(/[^a-z0-9_-]+/g, '-')
    .replace(/^-+|-+$/g, '') || 'gorsel-adi'
}

function clearFrames() {
  frames.value.forEach((frame) => URL.revokeObjectURL(frame.url))
  frames.value = []
  progress.value = 0
  message.value = ''
}

function resetFile() {
  cancelled = true
  clearFrames()
  if (videoUrl.value) URL.revokeObjectURL(videoUrl.value)
  videoUrl.value = ''
  file.value = null
  duration.value = 0
  naturalWidth.value = 0
  naturalHeight.value = 0
  if (fileInput.value) fileInput.value.value = ''
}

async function chooseFile(selected) {
  const selectedFile = selected?.[0]
  if (!selectedFile) return
  if (!selectedFile.type.startsWith('video/')) {
    message.value = 'Lütfen MP4, WebM veya tarayıcınızın desteklediği bir video seçin.'
    return
  }
  resetFile()
  file.value = selectedFile
  baseName.value = safeName(selectedFile.name.replace(/\.[^.]+$/, ''))
  videoUrl.value = URL.createObjectURL(selectedFile)
  await nextTick()
  video.value.load()
}

function onMetadata() {
  duration.value = video.value.duration
  naturalWidth.value = video.value.videoWidth
  naturalHeight.value = video.value.videoHeight
  outputWidth.value = naturalWidth.value
}

function seekTo(time) {
  return new Promise((resolve, reject) => {
    const element = video.value
    const done = () => {
      element.removeEventListener('seeked', done)
      element.removeEventListener('error', fail)
      resolve()
    }
    const fail = () => {
      element.removeEventListener('seeked', done)
      element.removeEventListener('error', fail)
      reject(new Error('Video karesi okunamadı.'))
    }
    element.addEventListener('seeked', done, { once: true })
    element.addEventListener('error', fail, { once: true })
    element.currentTime = Math.min(time, Math.max(0, duration.value - 0.001))
  })
}

function canvasToBlob(canvas) {
  return new Promise((resolve, reject) => {
    canvas.toBlob(
      (blob) => blob ? resolve(blob) : reject(new Error('WebP oluşturulamadı.')),
      'image/webp',
      quality.value / 100,
    )
  })
}

async function convert() {
  if (!canConvert.value) return
  clearFrames()
  cancelled = false
  processing.value = true
  message.value = 'Video karelere ayrılıyor…'

  const canvas = document.createElement('canvas')
  canvas.width = outputWidth.value
  canvas.height = outputHeight.value
  const context = canvas.getContext('2d', { alpha: false })
  const count = frameCount.value
  const padding = Math.max(2, String(count).length)
  const name = safeName(baseName.value)

  try {
    for (let index = 0; index < count; index += 1) {
      if (cancelled) throw new Error('İşlem iptal edildi.')
      const time = index / fps.value
      await seekTo(time)
      context.drawImage(video.value, 0, 0, canvas.width, canvas.height)
      const blob = await canvasToBlob(canvas)
      frames.value.push({
        blob,
        url: URL.createObjectURL(blob),
        name: `${name}-${String(index + 1).padStart(padding, '0')}.webp`,
        time,
      })
      progress.value = Math.round(((index + 1) / count) * 100)
      if (index % 5 === 0) {
        await new Promise((resolve) =>
          document.hidden ? setTimeout(resolve, 10) : requestAnimationFrame(resolve)
        )
      }
    }
    message.value = `${count} WebP karesi hazır.`
  } catch (error) {
    if (!cancelled) message.value = error.message || 'Dönüştürme sırasında bir sorun oluştu.'
  } finally {
    processing.value = false
  }
}

function cancel() {
  cancelled = true
  message.value = 'İşlem durduruluyor…'
}

const crcTable = (() => {
  const table = new Uint32Array(256)
  for (let n = 0; n < 256; n += 1) {
    let value = n
    for (let k = 0; k < 8; k += 1) value = value & 1 ? 0xedb88320 ^ (value >>> 1) : value >>> 1
    table[n] = value >>> 0
  }
  return table
})()

function crc32(data) {
  let crc = 0xffffffff
  for (let index = 0; index < data.length; index += 1) {
    crc = crcTable[(crc ^ data[index]) & 0xff] ^ (crc >>> 8)
  }
  return (crc ^ 0xffffffff) >>> 0
}

function u16(value) {
  return [value & 255, (value >>> 8) & 255]
}

function u32(value) {
  return [value & 255, (value >>> 8) & 255, (value >>> 16) & 255, (value >>> 24) & 255]
}

async function createZip(items) {
  const encoder = new TextEncoder()
  const localParts = []
  const centralParts = []
  let offset = 0

  for (const item of items) {
    const name = encoder.encode(item.name)
    const data = new Uint8Array(await item.blob.arrayBuffer())
    const crc = crc32(data)
    const localHeader = new Uint8Array([
      ...u32(0x04034b50), ...u16(20), ...u16(0x0800), ...u16(0), ...u16(0), ...u16(0),
      ...u32(crc), ...u32(data.length), ...u32(data.length), ...u16(name.length), ...u16(0),
    ])
    localParts.push(localHeader, name, data)

    const centralHeader = new Uint8Array([
      ...u32(0x02014b50), ...u16(20), ...u16(20), ...u16(0x0800), ...u16(0), ...u16(0), ...u16(0),
      ...u32(crc), ...u32(data.length), ...u32(data.length), ...u16(name.length), ...u16(0), ...u16(0),
      ...u16(0), ...u16(0), ...u32(0), ...u32(offset),
    ])
    centralParts.push(centralHeader, name)
    offset += localHeader.length + name.length + data.length
  }

  const centralSize = centralParts.reduce((sum, part) => sum + part.length, 0)
  const end = new Uint8Array([
    ...u32(0x06054b50), ...u16(0), ...u16(0), ...u16(items.length), ...u16(items.length),
    ...u32(centralSize), ...u32(offset), ...u16(0),
  ])
  return new Blob([...localParts, ...centralParts, end], { type: 'application/zip' })
}

async function downloadZip() {
  if (!frames.value.length) return
  message.value = 'ZIP hazırlanıyor…'
  const zip = await createZip(frames.value)
  const url = URL.createObjectURL(zip)
  const link = document.createElement('a')
  link.href = url
  link.download = `${safeName(baseName.value)}-webp.zip`
  link.click()
  setTimeout(() => URL.revokeObjectURL(url), 1000)
  message.value = `${frames.value.length} görsel ZIP olarak indirildi.`
}

function downloadFrame(frame) {
  const link = document.createElement('a')
  link.href = frame.url
  link.download = frame.name
  link.click()
}

onBeforeUnmount(() => {
  clearFrames()
  if (videoUrl.value) URL.revokeObjectURL(videoUrl.value)
})
</script>

<template>
  <main>
    <header class="topbar">
      <a class="brand" href="https://adash.me" target="_blank" rel="noopener noreferrer" aria-label="adash.me sitesini aç">
        <span class="brand-mark">A</span>
        <span class="brand-copy"><strong>adash labs</strong><small>mp4 to webp converter</small></span>
      </a>
      <div class="privacy-pill">
        <span class="privacy-dot"></span>
        %100 yerel · yükleme yok
      </div>
    </header>

    <section class="hero">
      <p class="eyebrow">MP4 → WEBP KARELERİ</p>
      <h1>Videonun her karesi,<br /><em>tek pakette.</em></h1>
      <p class="hero-copy">
        Videonu bırak, kare sıklığını ayarla ve tüm WebP görsellerini tek tıkla ZIP olarak indir.
        Dosyan tarayıcından asla çıkmaz.
      </p>
    </section>

    <section class="workspace">
      <div class="panel upload-panel">
        <div
          v-if="!file"
          class="dropzone"
          :class="{ dragging: isDragging }"
          role="button"
          tabindex="0"
          @click="fileInput.click()"
          @keydown.enter="fileInput.click()"
          @keydown.space.prevent="fileInput.click()"
          @dragenter.prevent="isDragging = true"
          @dragover.prevent="isDragging = true"
          @dragleave.prevent="isDragging = false"
          @drop.prevent="isDragging = false; chooseFile($event.dataTransfer.files)"
        >
          <div class="upload-icon" aria-hidden="true">↗</div>
          <h2>Videonu buraya bırak</h2>
          <p>veya dosyalarından seç</p>
          <button class="select-button" type="button">Video seç</button>
          <span class="formats">MP4, MOV, WebM · Tarayıcının desteklediği formatlar</span>
        </div>

        <div v-else class="video-card">
          <video
            ref="video"
            :src="videoUrl"
            controls
            playsinline
            preload="metadata"
            @loadedmetadata="onMetadata"
          ></video>
          <div class="file-meta">
            <div>
              <strong>{{ file.name }}</strong>
              <span>{{ formatTime(duration) }} · {{ naturalWidth }}×{{ naturalHeight }} · {{ fileSize }}</span>
            </div>
            <button class="icon-button" type="button" aria-label="Videoyu kaldır" @click="resetFile">×</button>
          </div>
        </div>
        <input
          ref="fileInput"
          class="sr-only"
          type="file"
          accept="video/mp4,video/webm,video/quicktime,video/*"
          @change="chooseFile($event.target.files)"
        />
      </div>

      <aside class="panel settings-panel">
        <div class="panel-heading">
          <span>01</span>
          <h2>Kare ayarları</h2>
        </div>

        <label class="field">
          <span class="label-row">
            <span>Saniyedeki kare</span>
            <strong>{{ fps }} FPS</strong>
          </span>
          <input v-model.number="fps" type="range" min="1" max="30" step="1" />
          <span class="hint">10 saniyelik video → {{ frameCount }} görsel</span>
        </label>

        <label class="field">
          <span class="label-row">
            <span>WebP kalitesi</span>
            <strong>%{{ quality }}</strong>
          </span>
          <input v-model.number="quality" type="range" min="30" max="100" step="1" />
          <span class="hint">Yüksek kalite, daha büyük dosya</span>
        </label>

        <label class="field">
          <span class="label-row"><span>Görsel genişliği</span></span>
          <select v-model.number="outputWidth" :disabled="!file">
            <option :value="naturalWidth">Orijinal ({{ naturalWidth || '—' }} px)</option>
            <option v-if="naturalWidth >= 1920" :value="1920">1920 px</option>
            <option v-if="naturalWidth >= 1280" :value="1280">1280 px</option>
            <option v-if="naturalWidth >= 854" :value="854">854 px</option>
            <option v-if="naturalWidth >= 640" :value="640">640 px</option>
          </select>
        </label>

        <label class="field">
          <span class="label-row"><span>Dosya adı</span></span>
          <div class="name-input">
            <input v-model="baseName" type="text" placeholder="gorsel-adi" maxlength="60" />
            <span>-01.webp</span>
          </div>
        </label>

        <div v-if="file && frameCount > 1000" class="warning">
          En fazla 1.000 kare üretilebilir. FPS değerini düşür.
        </div>

        <button v-if="!processing" class="primary-button" type="button" :disabled="!canConvert" @click="convert">
          <span>WebP karelerini oluştur</span>
          <span>→</span>
        </button>
        <button v-else class="primary-button stop" type="button" @click="cancel">
          İşlemi durdur
        </button>

        <div v-if="processing || progress" class="progress-area" aria-live="polite">
          <div class="progress-track"><span :style="{ width: `${progress}%` }"></span></div>
          <div class="progress-copy">
            <span>{{ message }}</span>
            <strong>%{{ progress }}</strong>
          </div>
        </div>
      </aside>
    </section>

    <section v-if="frames.length" class="results">
      <div class="results-heading">
        <div>
          <p class="eyebrow">02 · HAZIR</p>
          <h2>{{ frames.length }} kare oluşturuldu</h2>
          <p>{{ outputWidth }}×{{ outputHeight }} px · {{ formatBytes(totalSize) }} toplam</p>
        </div>
        <button class="download-button" type="button" :disabled="processing" @click="downloadZip">
          <span class="zip-badge">ZIP</span>
          Tümünü indir
          <span>↓</span>
        </button>
      </div>

      <div class="frame-grid">
        <button
          v-for="frame in frames"
          :key="frame.name"
          class="frame-card"
          type="button"
          :title="`${frame.name} dosyasını indir`"
          @click="downloadFrame(frame)"
        >
          <img :src="frame.url" :alt="`${frame.time.toFixed(2)} saniyedeki video karesi`" />
          <span>
            <strong>{{ frame.name }}</strong>
            <small>{{ frame.time.toFixed(2) }} sn · {{ formatBytes(frame.blob.size) }}</small>
          </span>
          <i aria-hidden="true">↓</i>
        </button>
      </div>
    </section>

    <footer>
      <a class="footer-brand" href="https://adash.me" target="_blank" rel="noopener noreferrer">adash labs</a>
      <p>MP4 to WebP Converter · Videoların cihazında kalır.</p>
      <a class="repo-link" href="https://github.com/adashlabs/mp4-to-webp" target="_blank" rel="noopener noreferrer">GitHub ↗</a>
    </footer>
  </main>
</template>

