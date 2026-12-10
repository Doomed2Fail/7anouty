<template>
  <div class="grid grid-cols-1 md:grid-cols-3 gap-5">
    <!-- Classic Left Blue Sidebar Panel -->
    <div class="rounded overflow-hidden border border-[#7ba2e7] bg-[#d6dff7]">
      <div
        class="px-3 py-2 font-bold text-xs text-[#215dc6] flex items-center justify-between"
        style="background: linear-gradient(90deg, #ffffff 0%, #c6d3f7 100%);"
      >
        <span>System Tasks</span>
        <span class="text-[10px]">^</span>
      </div>
      <div class="p-3 space-y-2 text-xs text-[#215dc6]">
        <NuxtLink to="/products" class="flex items-center gap-2 hover:underline font-semibold">
          <svg class="w-4 h-4 shrink-0" viewBox="0 0 24 24" fill="#ffdf73" stroke="#9c6f00" stroke-width="1.5">
            <path d="M3 6h6l2 2h10v11H3V6z" />
          </svg>
          Ouvrir 7anouty (Products)
        </NuxtLink>
        <NuxtLink to="/about" class="flex items-center gap-2 hover:underline">
          <svg class="w-4 h-4 shrink-0" viewBox="0 0 24 24" fill="#ffffff" stroke="#4a5568" stroke-width="1.5">
            <path d="M5 3h10l4 4v14H5V3z" />
          </svg>
          Lire About.txt
        </NuxtLink>
        <p class="pt-2 border-t border-[#b4c6ee] text-[11px] text-gray-700">
          Nuxt 3 | TP 1
        </p>
      </div>
    </div>

    <!-- Main Welcome Panel -->
    <div class="md:col-span-2 bg-white border border-[#aca899] p-6">
      <div class="pb-3 mb-4 border-b border-[#d4d0c8]">
        <h1 class="text-xl font-bold text-[#003399]">Bienvenue dans 7anouty</h1>
        <p class="text-xs text-gray-600 mt-1">
          Réalisé par <strong>ER-RAFIY Taha Amine</strong> et <strong>SAADEDDINE Zineb</strong>
        </p>
      </div>

      <p class="text-sm text-gray-800 mb-4 leading-relaxed">
        Bienvenue sur votre boutique e-commerce propulsée par <strong>Nuxt 3</strong> dans le cadre du TP 1 (Specialized Platform Development 2).
      </p>

      <div class="bg-[#ffffe1] border border-[#aca899] p-3 text-xs mb-5 flex items-start gap-2">
        <svg class="w-4 h-4 shrink-0 text-[#003399] mt-0.5" viewBox="0 0 20 20" fill="currentColor">
          <path fill-rule="evenodd" d="M18 10a8 8 0 11-16 0 8 8 0 0116 0zm-7-4a1 1 0 11-2 0 1 1 0 012 0zM9 9a1 1 0 000 2v3a1 1 0 001 1h1a1 1 0 100-2v-3a1 1 0 00-1-1H9z" clip-rule="evenodd" />
        </svg>
        <span>
          <strong>Astuce :</strong> Cliquez sur <strong>Products</strong> dans la barre des tâches, sur l'icône du bureau ou sur le bouton ci-dessous pour ouvrir l'explorateur de produits.
        </span>
      </div>

      <div class="flex flex-wrap gap-3">
        <NuxtLink to="/products" class="btn font-bold">
          Ouvrir Products
        </NuxtLink>
        <NuxtLink to="/about" class="btn">
          A propos du TP
        </NuxtLink>
      </div>
    </div>
  </div>
</template>
