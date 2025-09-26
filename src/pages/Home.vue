<!-- eslint-disable vue/multi-word-component-names -->
<script setup lang="ts">
import { ref, onMounted } from 'vue'
import { Swiper, SwiperSlide } from 'swiper/vue'
import 'swiper/css'

interface Product {
  id: number
  title: string
  description: string
  price: number
  thumbnail: string
}

const products = ref<Product[]>([])
const loading = ref(true)

onMounted(async () => {
  try {
    const res = await fetch('https://dummyjson.com/products?limit=10')
    const data = await res.json()
    products.value = data.products
  } finally {
    loading.value = false
  }
})
</script>

<template>
  <div class="space-y-8">
    <h1 class="text-2xl font-bold">Home Page</h1>
    <p class="text-gray-600">Welcome! You are logged in 🎉</p>

    <!-- Slider -->
    <div>
      <h2 class="text-xl font-semibold mb-4">Featured Products</h2>
      <Swiper :slides-per-view="1" :space-between="20" class="rounded-lg shadow overflow-hidden">
        <SwiperSlide v-for="item in products" :key="item.id">
          <div class="relative">
            <img :src="item.thumbnail" :alt="item.title" class="w-full h-64 object-cover" />
            <div class="absolute bottom-0 left-0 w-full bg-black/50 text-white p-4">
              <h3 class="text-lg font-bold">{{ item.title }}</h3>
              <p class="text-sm line-clamp-2">{{ item.description }}</p>
            </div>
          </div>
        </SwiperSlide>
      </Swiper>
    </div>

    <!-- List Product -->
    <div>
      <h2 class="text-xl font-semibold mb-4">All Products</h2>
      <div v-if="loading" class="text-gray-500">Loading...</div>
      <div v-else class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-6">
        <div
          v-for="item in products"
          :key="item.id"
          class="bg-white rounded-lg shadow hover:shadow-lg transition p-4 flex flex-col"
        >
          <img :src="item.thumbnail" :alt="item.title" class="w-full h-40 object-cover rounded-md mb-3" />
          <h3 class="font-bold text-lg mb-1">{{ item.title }}</h3>
          <p class="text-gray-500 text-sm line-clamp-2 mb-2">{{ item.description }}</p>
          <span class="text-blue-600 font-semibold mb-3">$ {{ item.price }}</span>
          <RouterLink
            :to="`/detail/${item.id}`"
            class="mt-auto text-center px-3 py-2 bg-blue-600 text-white rounded hover:bg-blue-700 transition"
          >
            View Detail
          </RouterLink>
        </div>
      </div>
    </div>
  </div>
</template>
