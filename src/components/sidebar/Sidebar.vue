<template>
  <aside
    class="fixed top-0 left-0 w-72 h-full bg-slate-800 text-gray-300 flex flex-col justify-between transform transition-transform duration-300 z-50 overflow-y-auto"
    :class="isOpen ? 'translate-x-0' : '-translate-x-full'"
  >
    <!-- Logo -->
    <div class="bg-white flex justify-center py-4">
      <img src="/src/assets/logo-silabu.png" alt="SILABU Logo" class="w-24" />
    </div>

    <!-- Navigation -->
    <nav class="px-4 mt-4 flex-1">
      <ul class="space-y-2">
        <li v-for="item in menuItems" :key="item.label">
          <a
            href="#"
            class="flex items-center gap-3 px-3 py-2 rounded-md text-sm hover:bg-slate-600 transition"
            :class="{ 'bg-sky-500 text-white font-semibold': item.active }"
          >
            <i :class="item.icon"></i>
            {{ item.label }}
          </a>
        </li>
      </ul>
    </nav>

    <!-- Footer -->
    <div class="border-t border-slate-600 px-6 py-4">
      <a href="#" class="block mb-2 hover:text-white transition"
        ><i class="fas fa-sign-out-alt mr-2"></i> Log out</a
      >
      <a href="#" class="block hover:text-white transition"
        ><i class="fas fa-question-circle mr-2"></i> Bantuan</a
      >
    </div>
  </aside>
</template>

<script setup>
defineProps({
  isOpen: Boolean,
})

defineEmits(['close'])

const menuItems = [
  { label: 'Beranda', icon: 'fas fa-home', active: true },
  { label: 'Data Pasien dan Permintaan', icon: 'fas fa-user-friends' },
  { label: 'Manajemen Sampel', icon: 'fas fa-vial' },
  { label: 'Pemeriksaan dan Hasil', icon: 'fas fa-microscope' },
  { label: 'Pelaporan', icon: 'fas fa-clipboard-list' },
  { label: 'Alat dan Reagen', icon: 'fas fa-toolbox' },
  { label: 'Riwayat Pasien', icon: 'fas fa-history' },
]
</script>
