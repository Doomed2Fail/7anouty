<template>
  <div class="bg-white border border-[#aca899] p-6">
    <div class="flex items-center gap-2 pb-3 mb-4 border-b border-[#d4d0c8]">
      <svg class="w-5 h-5 shrink-0" viewBox="0 0 24 24" fill="#ffffff" stroke="#4a5568" stroke-width="1.8">
        <path d="M5 3h10l4 4v14H5V3z" />
        <line x1="8" y1="12" x2="16" y2="12" stroke="#316ac5" />
        <line x1="8" y1="16" x2="14" y2="16" stroke="#718096" />
      </svg>
      <h1 class="text-lg font-bold text-[#003399]">About.txt (Notepad)</h1>
    </div>

    <div class="font-mono text-xs sm:text-sm space-y-3 text-gray-900 bg-[#fdfdfd] border border-[#d4d0c8] p-4">
      <p>========================================</p>
      <p>  7ANOUTY : TP 1 NUXT 3</p>
      <p>========================================</p>
      <p>Réalisé par :</p>
      <p>* ER-RAFIY Taha Amine</p>
      <p>* SAADEDDINE Zineb</p>
      <p>----------------------------------------</p>
      <p>Notions du cours implémentées :</p>
      <p>* Routage automatique via le dossier pages/</p>
      <p>* Layouts default.vue et products.vue</p>
      <p>* Composants auto-importés : ProductCard et ProductDetails</p>
      <p>* Route dynamique : pages/products/[id].vue et useRoute()</p>
      <p>* Données chargées via useFetch() sur FakeStore API</p>
    </div>

    <div class="mt-5 flex justify-end gap-2">
      <NuxtLink to="/products" class="btn font-bold">Voir Products</NuxtLink>
      <NuxtLink to="/" class="btn">Retour Home</NuxtLink>
    </div>
  </div>
</template>
