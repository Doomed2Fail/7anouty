<template>
  <div class="min-h-screen pb-14 px-3 sm:px-6 pt-5 flex gap-5 items-start">
    <!-- Desktop Icons -->
    <aside class="hidden lg:flex flex-col gap-3 shrink-0">
      <NuxtLink to="/" class="xp-desktop-icon">
        <span class="text-3xl leading-none mb-1">🖥️</span>
        <span>My Home</span>
      </NuxtLink>
      <NuxtLink to="/products" class="xp-desktop-icon">
        <span class="text-3xl leading-none mb-1">🛍️</span>
        <span>Nuxt Store</span>
      </NuxtLink>
      <NuxtLink to="/about" class="xp-desktop-icon">
        <span class="text-3xl leading-none mb-1">📄</span>
        <span>About.txt</span>
      </NuxtLink>
    </aside>

    <!-- Store Explorer Window -->
    <div class="xp-window flex-1 max-w-6xl mx-auto">
      <!-- Luna Blue Titlebar -->
      <div class="xp-titlebar">
        <div class="flex items-center gap-2 font-bold text-sm">
          <span>🛍️</span>
          <span>Product Merch Explorer — C:\NuxtStore\Products</span>
        </div>
        <div class="flex items-center gap-1">
          <span class="xp-ctrl-btn">_</span>
          <span class="xp-ctrl-btn">☐</span>
          <NuxtLink to="/" class="xp-ctrl-btn xp-ctrl-close">✕</NuxtLink>
        </div>
      </div>

      <!-- Menu bar -->
      <div class="xp-menubar">
        <NuxtLink to="/" class="hover:bg-[#316ac5] hover:text-white px-1.5">Home</NuxtLink>
        <NuxtLink to="/products" class="hover:bg-[#316ac5] hover:text-white px-1.5 font-bold">Products</NuxtLink>
        <NuxtLink to="/about" class="hover:bg-[#316ac5] hover:text-white px-1.5">About</NuxtLink>
        <span class="text-gray-500 px-1.5">View</span>
        <span class="text-gray-500 px-1.5">Tools</span>
      </div>

      <!-- Explorer Toolbar & Address Bar -->
      <div class="xp-addressbar flex-wrap">
        <NuxtLink to="/products" class="btn !py-0.5 !px-2.5">
          <span class="text-green-700 font-bold">⬅</span> Back
        </NuxtLink>
        <span class="text-gray-600 font-semibold">Address</span>
        <div class="xp-address-input flex items-center gap-2">
          <span>📂</span>
          <span>C:\NuxtStore\Products</span>
        </div>
        <NuxtLink to="/" class="btn !py-0.5 !px-3">
          🏠 Home
        </NuxtLink>
      </div>

      <!-- Window Body -->
      <div class="p-5 bg-white min-h-[65vh]">
        <slot />
      </div>

      <!-- Status Bar -->
      <div class="bg-[#ece9d8] border-t border-[#aca899] px-3 py-1 text-[11px] text-gray-700 flex justify-between">
        <span>FakeStore API Connected</span>
        <span>Internet | Nuxt 3</span>
      </div>
    </div>

    <!-- Authentic Windows XP Taskbar -->
    <footer class="xp-taskbar">
      <div class="flex items-stretch">
        <NuxtLink to="/" class="xp-start-btn">
          <svg class="w-4 h-4" viewBox="0 0 24 24">
            <path fill="#f25022" d="M1 3.5L10.5 2v9.5H1z" />
            <path fill="#7fba00" d="M11.5 1.9L23 0v11.5H11.5z" />
            <path fill="#00a4ef" d="M1 12.5h9.5V22L1 20.5z" />
            <path fill="#ffb900" d="M11.5 12.5H23V24l-11.5-1.9z" />
          </svg>
          <span>start</span>
        </NuxtLink>

        <div class="flex items-stretch pl-2">
          <NuxtLink to="/" class="xp-task-item">
            <span>🖥️</span>
            <span>Home</span>
          </NuxtLink>
          <NuxtLink to="/products" class="xp-task-item">
            <span>🛍️</span>
            <span>Products</span>
          </NuxtLink>
          <NuxtLink to="/about" class="xp-task-item">
            <span>📄</span>
            <span>About</span>
          </NuxtLink>
        </div>
      </div>

      <div class="xp-tray">
        <span>🔊</span>
        <span>🌐</span>
        <span class="font-semibold">XP 2026</span>
      </div>
    </footer>
  </div>
</template>
