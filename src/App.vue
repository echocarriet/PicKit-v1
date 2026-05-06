<script setup>
import { useRegisterSW } from 'virtual:pwa-register/vue'
import { computed } from 'vue'
import { RouterView } from 'vue-router'

const {
  needRefresh: updateAvailable,
  offlineReady: appOfflineReady,
  updateServiceWorker,
} = useRegisterSW({
  immediate: true,
})

const showPwaNotice = computed(() => updateAvailable.value || appOfflineReady.value)

const closePwaNotice = () => {
  updateAvailable.value = false
  appOfflineReady.value = false
}

const applyUpdate = async () => {
  await updateServiceWorker(true)
}
</script>

<template>
  <div class="min-h-screen bg-slate-50 text-slate-900">
    <header class="border-b border-slate-200 bg-white">
      <div class="mx-auto flex w-full items-center justify-between px-4 py-4">
        <h1 class="text-lg font-semibold">照片壓縮工具</h1>
        <span class="rounded-full bg-slate-100 px-3 py-1 text-xs text-slate-600">PWA</span>
      </div>
    </header>

    <main class="w-full px-4 py-6">
      <div class="mx-auto flex w-full justify-center">
        <RouterView />
      </div>
    </main>

    <div
      v-if="showPwaNotice"
      class="fixed inset-x-0 bottom-4 z-50 mx-auto w-[calc(100%-2rem)] max-w-md rounded-xl border border-slate-200 bg-white p-4 shadow-lg"
      role="status"
      aria-live="polite"
    >
      <p class="text-sm text-slate-700">
        {{ updateAvailable ? '有新版本可更新。' : 'App 已可離線使用。' }}
      </p>
      <div class="mt-3 flex items-center justify-end gap-2">
        <button
          type="button"
          class="rounded-md border border-slate-300 px-3 py-1.5 text-sm text-slate-700 transition hover:bg-slate-100"
          @click="closePwaNotice"
        >
          稍後
        </button>
        <button
          v-if="updateAvailable"
          type="button"
          class="rounded-md bg-sky-600 px-3 py-1.5 text-sm text-white transition hover:bg-sky-700"
          @click="applyUpdate"
        >
          立即更新
        </button>
      </div>
    </div>
  </div>
</template>
