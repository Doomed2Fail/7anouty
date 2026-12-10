<template>
  <div class="bg-white border border-[#aca899] p-6">
    <div class="flex items-center gap-2 pb-3 mb-4 border-b border-[#d4d0c8]">
      <span class="text-2xl">📄</span>
      <h1 class="text-lg font-bold text-[#003399]">About.txt — Notepad</h1>
    </div>

    <div class="font-mono text-xs sm:text-sm space-y-3 text-gray-900 bg-[#fdfdfd] border border-[#d4d0c8] p-4">
      <p>========================================</p>
      <p>  TP 1 — NUXT 3 (WINDOWS XP EDITION)</p>
      <p>========================================</p>
      <p>Notions du cours implémentées :</p>
      <p>- Routage automatique via le dossier pages/</p>
      <p>- Layouts default.vue &amp; products.vue</p>
      <p>- Composants auto-importés : ProductCard &amp; ProductDetails</p>
      <p>- Route dynamique : pages/products/[id].vue + useRoute()</p>
      <p>- Données chargées via useFetch() sur FakeStore API</p>
    </div>

    <div class="mt-5 flex justify-end gap-2">
      <NuxtLink to="/products" class="btn font-bold">OK — Voir Products</NuxtLink>
      <NuxtLink to="/" class="btn">Retour Home</NuxtLink>
    </div>
  </div>
</template>
