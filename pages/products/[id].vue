<template>
  <div>
    <div v-if="pending" class="py-16 text-center text-sm text-gray-600">
      Chargement du produit...
    </div>
    <ProductDetails v-else-if="product" :product="product" />
  </div>
</template>

<script setup>
  const { id } = useRoute().params
  const uri = 'https://fakestoreapi.com/products/' + id

  // Charger côté client pour éviter le blocage SSR de FakeStore API sur Netlify
  const { data: product, pending } = await useFetch(uri, {
    key: id,
    server: false
  })

  definePageMeta({
    layout: 'products'
  })
</script>
