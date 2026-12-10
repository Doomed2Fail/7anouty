<template>
  <div class="bg-[#ece9d8] border border-[#aca899] p-4 sm:p-6">
    <!-- XP Properties Tab Header -->
    <div class="flex items-center gap-1 border-b border-[#aca899] mb-4">
      <span class="bg-white border border-b-0 border-[#aca899] px-4 py-1.5 text-xs font-bold text-[#003399] rounded-t">
        Propriétés du produit
      </span>
      <span class="bg-[#e3dfd2] border border-b-0 border-[#aca899] px-4 py-1.5 text-xs text-gray-600 rounded-t">
        Détails
      </span>
    </div>

    <div class="bg-white border border-[#aca899] p-5 grid grid-cols-1 md:grid-cols-2 gap-8 items-center">
      <!-- Image Preview Box -->
      <div class="border border-[#7f9db9] bg-[#fdfdfd] p-6 flex items-center justify-center min-h-[300px]">
        <img :src="product.image" :alt="product.title" class="max-h-[300px] max-w-full object-contain" />
      </div>

      <!-- Product Info -->
      <div class="space-y-4">
        <div class="flex items-center gap-2">
          <span class="bg-[#d6dff7] border border-[#7ba2e7] text-[#003399] text-[11px] font-bold px-2.5 py-0.5 rounded-sm uppercase">
            {{ product.category }}
          </span>
        </div>

        <h2 class="text-xl font-bold text-[#003399] leading-snug">
          {{ product.title }}
        </h2>

        <div class="bg-[#ffffe1] border border-[#aca899] px-3 py-2 inline-block">
          <span class="text-sm font-bold text-[#2b7a0b]">Price - ${{ product.price }}</span>
        </div>

        <p class="text-xs text-gray-700">
          <strong>Product category :</strong> {{ product.category }}
        </p>

        <div class="border-t border-[#d4d0c8] pt-3">
          <h3 class="font-bold text-xs text-[#003399] mb-2 uppercase">
            Product description :
          </h3>
          <p class="text-xs sm:text-sm text-gray-800 leading-relaxed">
            {{ product.description }}
          </p>
        </div>

        <div class="pt-3 flex items-center gap-3">
          <NuxtLink to="/products" class="btn font-bold">
            &lt; Retour aux produits
          </NuxtLink>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
  const { product } = defineProps(['product'])
</script>
