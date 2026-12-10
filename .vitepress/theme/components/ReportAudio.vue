<script setup lang="ts">
// "Listen to this report" player for a monthly report (seo-reports.md).
// The MP3 lives in docs/public/audio/ and is a script written for listening,
// not a reading of the page; its transcript sits right below in a details block.
import { withBase } from 'vitepress'

defineProps<{
  src: string // path under docs/public, e.g. /audio/report-2026-12.mp3
  minutes: number
}>()
</script>

<template>
  <div class="report-audio">
    <div class="report-audio-label">
      Listen to this report <span class="report-audio-length">({{ minutes }} min)</span>
    </div>
    <audio controls preload="none" :src="withBase(src)">
      Your browser can't play this audio.
      <a :href="withBase(src)">Download the MP3</a> instead.
    </audio>
  </div>
</template>

<style scoped>
.report-audio {
  margin: 20px 0 8px;
  padding: 14px 16px;
  border: 1px solid var(--vp-c-divider);
  border-radius: 10px;
  background: var(--vp-c-bg-soft);
}
.report-audio-label {
  font-weight: 600;
  margin-bottom: 10px;
  color: var(--vp-c-text-1);
}
.report-audio-length {
  font-weight: 400;
  color: var(--vp-c-text-2);
}
.report-audio audio {
  display: block;
  width: 100%;
  min-height: 44px;
}
</style>
