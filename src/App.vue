<script setup lang="ts">
import { onBeforeUnmount, ref, useTemplateRef } from 'vue'

const canvasRef = useTemplateRef<HTMLCanvasElement>('canvas')
const videoRef = useTemplateRef<HTMLVideoElement>('video')

const videoUrl = ref<string>() // type: string | undefined
const isPreview = ref(false)

const reset = () => {
  if (videoUrl.value) {
    URL.revokeObjectURL(videoUrl.value)
    videoUrl.value = undefined
  }
  isPreview.value = false
}

// When you pass a method name directly to an event listener (like @input or @change),
// Vue automatically passes the native DOM event object as the first argument
const uploadVideo = (event: Event) => {
  const file = (event.target as HTMLInputElement).files?.[0]
  if (!file) return // the user closed the file dialog without choosing a file

  reset() // revoke the previous URL and clear the old preview
  videoUrl.value = URL.createObjectURL(file)
}

const getSnapshot = () => {
  const video = videoRef.value
  const canvas = canvasRef.value
  if (!video || !canvas) return

  const { videoWidth, videoHeight } = video
  if (!videoWidth || !videoHeight) return // metadata hasn't loaded yet

  canvas.width = videoWidth
  canvas.height = videoHeight

  const ctx = canvas.getContext('2d')
  if (!ctx) return

  ctx.drawImage(video, 0, 0, videoWidth, videoHeight)

  isPreview.value = true
}

const downloadSnapshot = async () => {
  const canvas = canvasRef.value
  if (!canvas) return

  // Prepare a blob that can be downloaded
  const blob = await new Promise<Blob | null>((resolve) => {
    canvas.toBlob(resolve, 'image/png')
  })
  if (!blob) return // toBlob can return null

  const url = URL.createObjectURL(blob)

  const link = document.createElement('a')
  link.href = url
  // without the download attribute the browser will try to open the link instead of downloading the file
  link.download = 'preview.png'
  link.click()

  URL.revokeObjectURL(url) // the URL is no longer needed
}

onBeforeUnmount(reset)
</script>

<template>
  <div class="page">
    <section class="card">
      <header class="toolbar">
        <h1 class="title">Генератор превью</h1>

        <div class="file-box">
          <input type="file" accept="video/*" @change="uploadVideo" />
        </div>

        <button class="btn" type="button" disabled>Предпросмотр</button>
        <button class="btn" type="button" :disabled="!isPreview" @click="downloadSnapshot">Скачать превью</button>
      </header>

      <div class="panels">
        <div class="panel">
          <div class="panel-head">Проигрыватель</div>
          <div class="panel-body">
            <video class="media" ref="video" controls :src="videoUrl" @pause="getSnapshot"></video>
          </div>
        </div>

        <div class="panel">
          <div class="panel-head">Превью</div>
          <div class="panel-body">
            <!-- Canvas -->
            <canvas class="media canvas" ref="canvas"></canvas>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<style scoped>
.page {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 24px;
  box-sizing: border-box;
  background:
    radial-gradient(1200px 600px at 10% -10%, rgba(40, 70, 120, 0.25), transparent 60%),
    linear-gradient(180deg, #0b1020 0%, #0a0e1b 100%);
  color: #e6e9f2;
  font-family: Inter, system-ui, -apple-system, 'Segoe UI', Roboto, sans-serif;
}

.card {
  width: 100%;
  max-width: 980px;
  padding: 24px;
  box-sizing: border-box;
  background: rgba(18, 22, 38, 0.85);
  border: 1px solid rgba(255, 255, 255, 0.07);
  border-radius: 24px;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.45);
}

/* Top bar */
.toolbar {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 20px;
  flex-wrap: wrap;
}

.title {
  margin: 0 auto 0 0;
  font-size: 22px;
  font-weight: 700;
  letter-spacing: -0.01em;
  color: #f1f3fa;
}

.file-box {
  display: flex;
  align-items: center;
  min-width: 300px;
  padding: 8px 12px;
  border: 1px dashed rgba(255, 255, 255, 0.1);
  border-radius: 12px;
  background: rgba(255, 255, 255, 0.02);
  color: #cfd5e6;
  font-size: 15px;
}

.btn {
  padding: 12px 16px;
  border: 1px solid rgba(255, 255, 255, 0.06);
  border-radius: 12px;
  background: rgba(70, 80, 105, 0.55);
  color: #9aa3ba;
  font: inherit;
  font-weight: 600;
  font-size: 15px;
  cursor: pointer;
}

.btn:disabled {
  opacity: 0.55;
  cursor: not-allowed;
}

/* Panels */
.panels {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 18px;
}

.panel {
  overflow: hidden;
  border: 1px solid rgba(255, 255, 255, 0.07);
  border-radius: 16px;
  background: rgba(14, 18, 32, 0.8);
}

.panel-head {
  padding: 12px 14px;
  font-size: 15px;
  font-weight: 700;
  color: #a7aec3;
  background: linear-gradient(180deg, rgba(255, 255, 255, 0.04), rgba(255, 255, 255, 0));
  border-bottom: 1px solid rgba(255, 255, 255, 0.06);
}

.panel-body {
  padding: 30px 14px 14px;
}

.media {
  display: block;
  width: 100%;
  aspect-ratio: 16 / 9;
  background: #000;
  border-radius: 0;
}

.canvas {
  background: #000;
}

/* Responsive */
@media (max-width: 760px) {
  .panels {
    grid-template-columns: 1fr;
  }

  .file-box {
    min-width: 0;
    width: 100%;
  }
}
</style>
