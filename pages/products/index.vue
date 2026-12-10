<template>
  <div>
    <!-- Explorer Folder Header -->
    <div class="flex items-center justify-between pb-3 mb-5 border-b border-[#d4d0c8]">
      <div class="flex items-center gap-2">
        <svg class="w-5 h-5 shrink-0" viewBox="0 0 24 24" fill="#ffdf73" stroke="#9c6f00" stroke-width="1.5">
          <path d="M3 6h6l2 2h10v11H3V6z" />
        </svg>
        <h2 class="font-bold text-sm text-[#003399]">
          Catalogue des produits ({{ products?.length || 0 }} objets)
        </h2>
      </div>
      <span class="text-xs text-gray-500">Affichage : Miniatures</span>
    </div>

    <div v-if="pending" class="py-16 text-center text-sm text-gray-600">
      Chargement des produits...
    </div>

    <div v-else class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-4">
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

  // Charger côté client pour éviter le blocage SSR de FakeStore API sur Netlify
  const { data: products, pending } = await useFetch('https://fakestoreapi.com/products', {
    server: false
  })
</script>
