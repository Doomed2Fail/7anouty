<template>
  <div class="grid grid-cols-1 md:grid-cols-3 gap-5">
    <!-- Classic XP Left Blue Sidebar Panel -->
    <div class="rounded overflow-hidden border border-[#7ba2e7] bg-[#d6dff7]">
      <div
        class="px-3 py-2 font-bold text-xs text-[#215dc6] flex items-center justify-between"
        style="background: linear-gradient(90deg, #ffffff 0%, #c6d3f7 100%);"
      >
        <span>System Tasks</span>
        <span>▲</span>
      </div>
      <div class="p-3 space-y-2 text-xs text-[#215dc6]">
        <NuxtLink to="/products" class="flex items-center gap-2 hover:underline font-semibold">
          <span>🛍️</span> Ouvrir la boutique Products
        </NuxtLink>
        <NuxtLink to="/about" class="flex items-center gap-2 hover:underline">
          <span>📄</span> Lire About.txt
        </NuxtLink>
        <p class="pt-2 border-t border-[#b4c6ee] text-[11px] text-gray-700">
          Nuxt 3 Edition · Windows XP Luna Theme
        </p>
      </div>
    </div>

    <!-- Main Welcome Panel -->
    <div class="md:col-span-2 bg-white border border-[#aca899] p-6">
      <div class="flex items-center gap-3 pb-3 mb-4 border-b border-[#d4d0c8]">
        <span class="text-3xl">🪟</span>
        <div>
          <h1 class="text-xl font-bold text-[#003399]">Bienvenue dans Nuxt Store XP</h1>
          <p class="text-xs text-gray-600">TP 1 — Specialized Platform Development 2 (Nuxt 3)</p>
        </div>
      </div>

      <p class="text-sm text-gray-800 mb-4 leading-relaxed">
        Bienvenue sur votre boutique e-commerce propulsée par <strong>Nuxt 3</strong> et habillée en véritable interface <strong>Windows XP</strong>.
      </p>

      <div class="bg-[#ffffe1] border border-[#aca899] p-3 text-xs mb-5 flex items-start gap-2">
        <span>💡</span>
        <span>
          <strong>Astuce :</strong> Cliquez sur <strong>Products</strong> dans la barre des tâches, sur l'icône du bureau ou sur le bouton ci-dessous pour ouvrir l'explorateur de produits.
        </span>
      </div>

      <div class="flex flex-wrap gap-3">
        <NuxtLink to="/products" class="btn font-bold">
          🛍️ Ouvrir Products
        </NuxtLink>
        <NuxtLink to="/about" class="btn">
          📄 À propos du TP
        </NuxtLink>
      </div>
    </div>
  </div>
</template>
