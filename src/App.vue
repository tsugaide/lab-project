<script setup>
import Sidebar from './components/sidebar/Sidebar.vue'
import Header from './components/sidebar/Header.vue'
import { ref } from 'vue'
import { RouterView } from 'vue-router'

const isSidebarOpen = ref(false)
</script>

<template>
  <Sidebar :is-open="isSidebarOpen" @close="isSidebarOpen = false" />
  <div class="flex-1 flex flex-col">
    <div>
      <Header @toggleSidebar="isSidebarOpen = !isSidebarOpen" />
    </div>
    <div @click="isSidebarOpen = false">
      <RouterView />
    </div>
  </div>
</template>
