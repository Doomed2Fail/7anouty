<template>
  <div class="min-h-screen pb-14 px-3 sm:px-6 pt-5 flex gap-5 items-start">
    <!-- Desktop Icons (left column) -->
    <aside class="hidden md:flex flex-col gap-3 shrink-0">
      <NuxtLink to="/" class="xp-desktop-icon">
        <svg class="w-9 h-9 mb-1" viewBox="0 0 32 32" fill="none">
          <rect x="4" y="4" width="24" height="17" rx="2" fill="#e6f0ff" stroke="#1b4ba8" stroke-width="2" />
          <rect x="7" y="7" width="18" height="11" fill="#3a86ff" />
          <rect x="12" y="21" width="8" height="4" fill="#b8c4d4" stroke="#4a5568" stroke-width="1.5" />
          <rect x="8" y="25" width="16" height="3" rx="1" fill="#d4d0c8" stroke="#4a5568" stroke-width="1.5" />
        </svg>
        <span>My Home</span>
      </NuxtLink>

      <NuxtLink to="/products" class="xp-desktop-icon">
        <svg class="w-9 h-9 mb-1" viewBox="0 0 32 32" fill="none">
          <path d="M3 8a2 2 0 0 1 2-2h7l2.5 3H27a2 2 0 0 1 2 2v14a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V8z" fill="#f7c948" stroke="#9c6f00" stroke-width="1.8" />
          <path d="M3 12h26v13a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V12z" fill="#ffdf73" stroke="#9c6f00" stroke-width="1.8" />
        </svg>
        <span>7anouty</span>
      </NuxtLink>

      <NuxtLink to="/about" class="xp-desktop-icon">
        <svg class="w-9 h-9 mb-1" viewBox="0 0 32 32" fill="none">
          <path d="M7 4h12l6 6v18H7V4z" fill="#ffffff" stroke="#4a5568" stroke-width="1.8" />
          <path d="M19 4v6h6" fill="#d4d0c8" stroke="#4a5568" stroke-width="1.5" />
          <line x1="10" y1="14" x2="22" y2="14" stroke="#316ac5" stroke-width="1.5" />
          <line x1="10" y1="18" x2="22" y2="18" stroke="#718096" stroke-width="1.5" />
          <line x1="10" y1="22" x2="18" y2="22" stroke="#718096" stroke-width="1.5" />
        </svg>
        <span>About.txt</span>
      </NuxtLink>
    </aside>

    <!-- Main Windows XP Window -->
    <div class="xp-window flex-1 max-w-5xl mx-auto">
      <!-- Luna Blue Titlebar -->
      <div class="xp-titlebar">
        <div class="flex items-center gap-2 font-bold text-sm">
          <svg class="w-4 h-4 shrink-0" viewBox="0 0 24 24" fill="none">
            <rect x="2" y="3" width="20" height="14" rx="1.5" fill="#e6f0ff" stroke="#0f1089" stroke-width="1.5" />
            <rect x="4" y="5" width="16" height="10" fill="#59a2ff" />
            <rect x="8" y="18" width="8" height="3" fill="#ffffff" />
          </svg>
          <span>7anouty — Windows XP</span>
        </div>
        <div class="flex items-center gap-1">
          <span class="xp-ctrl-btn">_</span>
          <span class="xp-ctrl-btn">[]</span>
          <NuxtLink to="/" class="xp-ctrl-btn xp-ctrl-close">X</NuxtLink>
        </div>
      </div>

      <!-- Menu bar -->
      <div class="xp-menubar">
        <NuxtLink to="/" class="hover:bg-[#316ac5] hover:text-white px-1.5">Home</NuxtLink>
        <NuxtLink to="/products" class="hover:bg-[#316ac5] hover:text-white px-1.5">Products</NuxtLink>
        <NuxtLink to="/about" class="hover:bg-[#316ac5] hover:text-white px-1.5">About</NuxtLink>
        <span class="text-gray-500 px-1.5">Help</span>
      </div>

      <!-- Address Bar -->
      <div class="xp-addressbar">
        <span class="text-gray-600 font-semibold">Address</span>
        <div class="xp-address-input flex items-center gap-2">
          <svg class="w-3.5 h-3.5 shrink-0" viewBox="0 0 24 24" fill="#f7c948" stroke="#9c6f00" stroke-width="1.5">
            <path d="M3 6h6l2 2h10v11H3V6z" />
          </svg>
          <span>C:\7anouty\Desktop</span>
        </div>
        <NuxtLink to="/products" class="btn !py-0.5 !px-3">
          <svg class="w-3 h-3 text-green-700" viewBox="0 0 16 16" fill="currentColor">
            <path d="M4 2l10 6-10 6V2z" />
          </svg>
          Go
        </NuxtLink>
      </div>

      <!-- Window Content -->
      <div class="p-5 sm:p-7 bg-[#ece9d8]">
        <slot />
      </div>

      <!-- Status Bar -->
      <div class="bg-[#ece9d8] border-t border-[#aca899] px-3 py-1 text-[11px] text-gray-700 flex justify-between">
        <span>Ready</span>
        <span>My Computer | 7anouty</span>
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
            <svg class="w-3.5 h-3.5 shrink-0" viewBox="0 0 24 24" fill="none">
              <rect x="2" y="3" width="20" height="14" rx="1" fill="#e6f0ff" stroke="#0f1089" stroke-width="1.5" />
              <rect x="4" y="5" width="16" height="10" fill="#59a2ff" />
            </svg>
            <span>Home</span>
          </NuxtLink>
          <NuxtLink to="/products" class="xp-task-item">
            <svg class="w-3.5 h-3.5 shrink-0" viewBox="0 0 24 24" fill="#ffdf73" stroke="#9c6f00" stroke-width="1.5">
              <path d="M3 6h6l2 2h10v11H3V6z" />
            </svg>
            <span>Products</span>
          </NuxtLink>
          <NuxtLink to="/about" class="xp-task-item">
            <svg class="w-3.5 h-3.5 shrink-0" viewBox="0 0 24 24" fill="#ffffff" stroke="#1844a6" stroke-width="1.5">
              <path d="M5 3h10l4 4v14H5V3z" />
            </svg>
            <span>About</span>
          </NuxtLink>
        </div>
      </div>

      <div class="xp-tray">
        <svg class="w-3.5 h-3.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
          <path d="M11 5L6 9H2v6h4l5 4V5z" />
          <path d="M15.5 8.5a5 5 0 0 1 0 7" />
        </svg>
        <span class="font-semibold">7anouty XP</span>
      </div>
    </footer>
  </div>
</template>
