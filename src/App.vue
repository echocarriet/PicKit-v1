<script setup>
import { computed } from 'vue'
import { RouterLink, RouterView } from 'vue-router'
import { useRegisterSW } from 'virtual:pwa-register/vue'

const {
  needRefresh: updateAvailable,
  offlineReady: appOfflineReady,
  updateServiceWorker,
} = useRegisterSW({
  immediate: true,
})

const showPwaNotice = computed(
  () => updateAvailable.value || appOfflineReady.value,
)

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
      <div class="mx-auto flex w-full max-w-5xl items-center justify-between px-4 py-4">
        <h1 class="text-lg font-semibold">照片編輯工具</h1>
        <nav class="flex items-center gap-4 text-sm">
          <RouterLink to="/" class="transition hover:text-sky-600">Home</RouterLink>
          <RouterLink to="/about" class="transition hover:text-sky-600">About</RouterLink>
        </nav>
      </div>
    </header>
    <main class="mx-auto w-full max-w-5xl px-4 py-8">
      <RouterView />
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
