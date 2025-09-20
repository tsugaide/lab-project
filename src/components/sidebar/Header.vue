<template>
  <header class="bg-sky-500 flex justify-between items-center px-4 py-6 sticky top-0 z-40">
    <div class="flex items-center">
      <button @click="$emit('toggleSidebar')" class="mr-3 text-lg text-black">
        <i class="fa-solid fa-bars"></i>
      </button>
      <img src="/src/assets/logo2.png" alt="logo" class="w-20" />
    </div>

    <div class="flex items-center gap-3 mr-6">
      <div class="w-8 h-8 bg-slate-600 rounded-full flex items-center justify-center">
        <i class="fas fa-user text-white"></i>
      </div>
      <p class="text-sm font-semibold">Adi Nugraha</p>
    </div>
  </header>
</template>
