<template>
  <div>
    <!-- Explorer Folder Header -->
    <div class="flex items-center justify-between pb-3 mb-5 border-b border-[#d4d0c8]">
      <div class="flex items-center gap-2">
        <span class="text-lg">📂</span>
        <h2 class="font-bold text-sm text-[#003399]">
          Catalogue des produits ({{ products?.length || 0 }} objets)
        </h2>
      </div>
      <span class="text-xs text-gray-500">Affichage : Miniatures</span>
    </div>

    <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-4">
      <div v-for="p in products" :key="p.id">
        <ProductCard :product="p" />
      </div>
    </div>
  </div>
</template>

<script setup>
  definePageMeta({
    layout: 'products'
  })

  // Récupérer les produits depuis l'API
  const { data: products } = await useFetch('https://fakestoreapi.com/products')
</script>
