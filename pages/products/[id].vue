<template>
  <div>
    <ProductDetails v-if="product" :product="product" />
  </div>
</template>

<script setup>
  const { id } = useRoute().params
  const uri = 'https://fakestoreapi.com/products/' + id

  // Récupérer le produit correspondant à l'id
  const { data: product } = await useFetch(uri, { key: id })

  definePageMeta({
    layout: 'products'
  })
</script>
