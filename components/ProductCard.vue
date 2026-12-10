<template>
  <div class="card flex flex-col justify-between text-center">
    <div>
      <div class="bg-[#f9f9f9] border border-[#e0ded4] p-3 mb-3 flex items-center justify-center h-36">
        <img :src="product.image" :alt="product.title" class="max-h-28 max-w-[85%] object-contain" />
      </div>
      <p class="font-bold text-xs text-gray-900 mb-1 truncate" :title="product.title">
        {{ product.title }}
      </p>
      <p class="text-xs font-bold text-[#2b7a0b] mb-3">
        ${{ product.price }}
      </p>
    </div>

    <NuxtLink :to="`/products/${product.id}`" class="btn w-full">
      🔍 View details
    </NuxtLink>
  </div>
</template>

<script setup>
  const { product } = defineProps(['product'])
</script>
