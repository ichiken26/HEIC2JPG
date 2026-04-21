<script setup>
import { ref } from 'vue'
import heic2any from 'heic2any'
import JSZip from 'jszip'  // zip化

const selectedFiles = ref([]) // 複数ファイル対応
const fileInputRef = ref(null)
const quality = ref(0.50) // JPG品質
const showJpegAdvanced = ref(false)
const isConverting = ref(false)
const isDownloadingZip = ref(false)
const isDragOver = ref(false)
const errorMessage = ref('')
const results = ref([])

function setSelectedFiles(files) {
  resetResult()
  selectedFiles.value = files
}

function onFileChange(event) {
  const files = Array.from(event.target.files ?? [])
  setSelectedFiles(files)
}

function openFilePicker() {
  fileInputRef.value?.click()
}

function onDragOver() {
  isDragOver.value = true
}

function onDragLeave() {
  isDragOver.value = false
}

function onDrop(event) {
  isDragOver.value = false
  const files = Array.from(event.dataTransfer?.files ?? [])
  setSelectedFiles(files)
}

function clearResultUrls() {
  for (const item of results.value) {
    URL.revokeObjectURL(item.url)
  }
}

function resetResult() {
  errorMessage.value = ''
  clearResultUrls()
  results.value = []
}

function formatBytes(bytes) {
  if (bytes < 1024) return `${bytes} B`
  if (bytes < 1024 * 1024) return `${(bytes / 1024).toFixed(1)} KB`
  return `${(bytes / (1024 * 1024)).toFixed(2)} MB`
}

function changeExtension(filename, ext) {
  const dotIndex = filename.lastIndexOf('.')
  const base = dotIndex >= 0 ? filename.slice(0, dotIndex) : filename
  return `${base}.${ext}`
}

function blobToDownloadUrl(blob) {
  return URL.createObjectURL(blob)
}

function getJpegQuality() {
  const parsed = Number(quality.value)
  if (!Number.isFinite(parsed)) return 0.5
  return Math.min(0.8, Math.max(0.3, parsed))
}

function loadImageFromBlob(blob) {
  return new Promise((resolve, reject) => {
    const url = URL.createObjectURL(blob)
    const img = new Image()
    img.onload = () => {
      URL.revokeObjectURL(url)
      resolve(img)
    }
    img.onerror = () => {
      URL.revokeObjectURL(url)
      reject(new Error('画像の読み込みに失敗しました'))
    }
    img.src = url
  })
}

function canvasToBlob(canvas, mimeType, qualityValue) {
  return new Promise((resolve, reject) => {
    canvas.toBlob(
      (blob) => {
        if (!blob) {
          reject(new Error('Blobの生成に失敗しました'))
          return
        }
        resolve(blob)
      },
      mimeType,
      qualityValue
    )
  })
}

async function convertFile() {
  if (selectedFiles.value.length === 0) {
    errorMessage.value = 'ファイルを選んでください'
    return
  }

  resetResult()
  isConverting.value = true

  try {
    const failedFiles = []

    for (const originalFile of selectedFiles.value) {
      try {
        const fileName = originalFile.name.toLowerCase()
        const isHeic = fileName.endsWith('.heic') || fileName.endsWith('.heif')

        let sourceBlob
        let finalBlob

        if (isHeic) {
          // HEIC/HEIF -> JPEG
          const converted = await heic2any({
            blob: originalFile,
            toType: 'image/jpeg',
            quality: getJpegQuality(),
          })

          sourceBlob = Array.isArray(converted) ? converted[0] : converted
          // heic2any が既に目的形式へ変換しているため、再エンコードしない
          finalBlob = sourceBlob
        } else if (
          fileName.endsWith('.jpg') ||
          fileName.endsWith('.jpeg')
        ) {
          // すでにJPEGなら再エンコードせず、そのまま使う
          sourceBlob = originalFile
          finalBlob = sourceBlob
        } else {
          throw new Error('非対応形式')
        }

        if (!finalBlob) {
          // 形式変換が必要なケースのみ Canvas で再エンコードする
          const img = await loadImageFromBlob(sourceBlob)
          const canvas = document.createElement('canvas')
          canvas.width = img.width
          canvas.height = img.height

          const ctx = canvas.getContext('2d')
          if (!ctx) {
            throw new Error('Canvasの初期化に失敗しました')
          }

          ctx.drawImage(img, 0, 0)

          finalBlob = await canvasToBlob(
            canvas,
            'image/jpeg',
            getJpegQuality()
          )
        }

        const ext = 'jpg'
        results.value.push({
          name: changeExtension(originalFile.name, ext),
          url: blobToDownloadUrl(finalBlob),
          sizeText: formatBytes(finalBlob.size),
          blob: finalBlob,
        })
      } catch (_error) {
        failedFiles.push(originalFile.name)
      }
    }

    if (results.value.length === 0) {
      errorMessage.value = '変換できるファイルがありませんでした'
    } else if (failedFiles.length > 0) {
      errorMessage.value = `${failedFiles.length}件のファイルを変換できませんでした`
    }
  } catch (error) {
    errorMessage.value = error instanceof Error ? error.message : '変換に失敗しました'
  } finally {
    isConverting.value = false
  }
}

async function downloadAllAsZip() {
  if (results.value.length === 0 || isDownloadingZip.value) return

  isDownloadingZip.value = true

  try {
    const zip = new JSZip()
    for (const item of results.value) {
      const fileBuffer = await item.blob.arrayBuffer()
      zip.file(item.name, fileBuffer)
    }

    const zipBlob = await zip.generateAsync({ type: 'blob' })
    const zipUrl = URL.createObjectURL(zipBlob)
    const downloadLink = document.createElement('a')
    downloadLink.href = zipUrl
    downloadLink.download = `converted-images-${Date.now()}.zip`
    downloadLink.click()
    URL.revokeObjectURL(zipUrl)
  } catch (_error) {
    errorMessage.value = 'ZIPの作成に失敗しました'
  } finally {
    isDownloadingZip.value = false
  }
}
</script>

<template>
  <main class="container">
    <h1>HEIC 変換ツール</h1>
    <p class="desc">
      HEIC / HEIF を JPG に変換してダウンロードできます。
    </p>

    <div class="card">
      <label class="label">画像ファイル</label>
      <div
        class="dropzone"
        :class="{ 'is-dragover': isDragOver }"
        @click="openFilePicker"
        @dragover.prevent="onDragOver"
        @dragleave.prevent="onDragLeave"
        @drop.prevent="onDrop"
      >
        <p class="dropzone-text">ここにドラッグ＆ドロップ</p>
        <p class="dropzone-subtext">またはクリックしてファイルを選択</p>
        <ul v-if="selectedFiles.length > 0" class="dropzone-file-list">
          <li v-for="file in selectedFiles" :key="file.name + file.size">
            {{ file.name }} ({{ formatBytes(file.size) }})
          </li>
        </ul>
        <input
          ref="fileInputRef"
          class="file-input-hidden"
          type="file"
          multiple
          accept=".heic,.heif,.jpg,.jpeg"
          @change="onFileChange"
        />
      </div>
      <button
        type="button"
        class="advanced-toggle"
        :aria-expanded="showJpegAdvanced"
        @click="showJpegAdvanced = !showJpegAdvanced"
      >
        {{ showJpegAdvanced ? '▲ JPG品質（発展設定）' : '▼ JPG品質（発展設定）' }}
      </button>
      <div v-if="showJpegAdvanced" class="advanced-panel">
        <label class="label">
          JPG品質: {{ Math.round(getJpegQuality() * 100) }}%
        </label>
        <input
          v-model.number="quality"
          type="range"
          min="0.3"
          max="0.8"
          step="0.05"
        />
      </div>

      <button class="button" :disabled="isConverting" @click="convertFile">
        {{ isConverting ? '一括変換中...' : '一括変換する' }}
      </button>

      <p v-if="errorMessage" class="error">
        {{ errorMessage }}
      </p>

      <div v-if="results.length > 0" class="result">
        <div class="result-header">
          <p>変換完了: {{ results.length }}件</p>
          <button
            type="button"
            class="zip-button"
            :disabled="isDownloadingZip"
            @click="downloadAllAsZip"
          >
            {{ isDownloadingZip ? 'ZIP作成中...' : '一括ダウンロード（ZIP）' }}
          </button>
        </div>
        <ul class="result-list">
          <li v-for="item in results" :key="item.name + item.sizeText">
            <span>{{ item.name }} ({{ item.sizeText }})</span>
            <a :href="item.url" :download="item.name" class="download-link">
              ダウンロード
            </a>
          </li>
        </ul>
      </div>
    </div>
  </main>
</template>

<style scoped>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
}

.container {
  max-width: 720px;
  margin: 40px auto;
  padding: 0 16px;
  font-family: sans-serif;
}

.desc {
  color: #555;
  margin-bottom: 20px;
}

.card {
  border: 1px solid #ddd;
  border-radius: 12px;
  padding: 20px;
  display: grid;
  gap: 12px;
}

.label {
  font-weight: 700;
  margin-top: 8px;
}

.dropzone {
  width: 100%;
  min-height: 120px;
  padding: 16px;
  border: 2px dashed #bbb;
  border-radius: 10px;
  background: #fafafa;
  color: #333;
  cursor: pointer;
  display: grid;
  place-content: center;
  text-align: center;
  gap: 6px;
  transition: background-color 0.15s ease, border-color 0.15s ease;
}

.dropzone:hover {
  border-color: #777;
  background: #f4f4f4;
}

.dropzone.is-dragover {
  border-color: #1f6feb;
  background: #eaf2ff;
}

.dropzone-text {
  margin: 0;
  font-weight: 700;
}

.dropzone-subtext {
  margin: 0;
  color: #666;
  font-size: 0.92rem;
}

.dropzone-file-list {
  margin: 6px 0 0;
  width: 100%;
  max-height: 140px;
  overflow: auto;
  padding-left: 18px;
  text-align: left;
  color: #444;
}

.file-input-hidden {
  display: none;
}

.advanced-toggle {
  padding: 10px 12px;
  border: 1px solid #bbb;
  border-radius: 8px;
  background: #fff;
  color: #333;
  cursor: pointer;
  text-align: left;
}

.advanced-panel {
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  padding: 10px 12px;
  background: #fafafa;
}

.button {
  margin-top: 8px;
  padding: 12px 16px;
  border: none;
  border-radius: 8px;
  background: #222;
  color: white;
  cursor: pointer;
}

.button:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.error {
  color: #c62828;
  font-weight: 700;
}

.result {
  margin-top: 8px;
  padding: 12px;
  background: #f6f6f6;
  border-radius: 8px;
}

.result-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  margin-bottom: 6px;
}

.result-header p {
  margin: 0;
}

.zip-button {
  padding: 8px 12px;
  border: 1px solid #999;
  border-radius: 8px;
  background: #fff;
  cursor: pointer;
  font-weight: 700;
}

.zip-button:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.download-link {
  display: inline-block;
}

.result-list {
  margin: 0;
  padding-left: 20px;
}

.result-list li {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  padding: 6px 0;
}
</style>