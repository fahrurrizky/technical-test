<!-- eslint-disable vue/multi-word-component-names -->
<script setup lang="ts">
import { useRouter } from 'vue-router'
import { useAuthStore } from '@/stores/Auth'
import { ref } from 'vue'

const router = useRouter()
const auth = useAuthStore()

const username = ref('')
const password = ref('')

async function handleLogin() {
  try {
    const res = await fetch('https://dummyjson.com/auth/login', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        username: username.value,
        password: password.value,
      }),
    })

    if (!res.ok) throw new Error('Login failed')
    const data = await res.json()

    auth.login(data.token)
    router.push('/home')
  } catch {
    alert('Invalid login')
  }
}
</script>

<template>
  <div class="flex items-center justify-center min-h-screen font-sans">
    <div class="relative flex w-[768px] max-w-full min-h-[480px] bg-white rounded-xl shadow-lg overflow-hidden">
      <!-- Sign In -->
      <div class="flex flex-col justify-center items-center w-1/2 px-12">
        <form @submit.prevent="handleLogin" class="w-full text-center">
          <h1 class="text-2xl font-bold mb-4">Sign In</h1>

          <div class="flex justify-center gap-3 my-4">
            <a href="#" class="flex items-center justify-center w-10 h-10 border rounded-full">
              <i class="fab fa-facebook-f text-blue-600"></i>
            </a>
            <a href="#" class="flex items-center justify-center w-10 h-10 border rounded-full">
              <i class="fab fa-google-plus-g text-red-500"></i>
            </a>
            <a href="#" class="flex items-center justify-center w-10 h-10 border rounded-full">
              <i class="fab fa-linkedin-in text-blue-700"></i>
            </a>
          </div>

          <span class="text-sm text-gray-500">atau gunakan akun anda</span>

          <input
            v-model="username"
            type="text"
            placeholder="Email / Username"
            required
            class="block w-full mt-3 px-4 py-2 rounded bg-gray-100 border border-gray-300 focus:ring-2 focus:ring-teal-500 focus:outline-none"
          />
          <input
            v-model="password"
            type="password"
            placeholder="Password"
            required
            class="block w-full mt-3 px-4 py-2 rounded bg-gray-100 border border-gray-300 focus:ring-2 focus:ring-teal-500 focus:outline-none"
          />

          <a href="#" class="block mt-3 text-sm text-gray-500 hover:underline">
            Lupa kata sandi anda?
          </a>

          <button
            type="submit"
            class="mt-4 px-6 py-2 rounded-full bg-teal-500 text-white font-semibold uppercase text-sm tracking-wider hover:bg-teal-600 transition"
          >
            Login
          </button>
        </form>
      </div>

      <!-- Overlay -->
      <div
        class="flex flex-col justify-center items-center w-1/2 px-10 text-center bg-gradient-to-r from-teal-700 to-teal-500 text-white"
      >
        <h1 class="text-3xl font-bold mb-4">Halo, Teman!</h1>
        <p class="text-sm max-w-xs">
          Silahakan login untuk melanjutkan ke halaman utama.
        </p>
      </div>
    </div>
  </div>
</template>
