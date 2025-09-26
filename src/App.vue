<script setup lang="ts">
import { RouterLink, RouterView, useRouter } from 'vue-router'
import { useAuthStore } from '@/stores/Auth'

const router = useRouter()
const auth = useAuthStore()

function handleLogout() {
  auth.logout()
  router.push('/login')
}
</script>

<template>
  <!-- Container -->
  <div class="w-full mx-auto">
    <!-- Header -->
    <header v-if="auth.token" class="flex items-center justify-between py-4 border-b border-gray-200">
      <div class="flex items-center gap-6">
        <nav class="space-x-6 font-medium">
          <RouterLink to="/home" class="text-blue-600 hover:underline">Home</RouterLink>
          <RouterLink to="/about" class="text-blue-600 hover:underline">About</RouterLink>
        </nav>
      </div>

      <!-- Logout -->
      <button
        v-if="auth.token"
        @click="handleLogout"
        class="px-4 py-2 rounded bg-red-500 text-white hover:bg-red-600 transition"
      >
        Logout
      </button>
    </header>

    <!-- Main Content -->
    <main class="py-8">
      <RouterView />
    </main>
  </div>
</template>
