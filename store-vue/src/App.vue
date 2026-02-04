<template>
  <Navbar />

  <main class="content">
    <router-view />
  </main>

  <Footer />
</template>

<script setup>
import Navbar from './components/Navbar.vue'
import Footer from './components/Footer.vue'
</script>

<style>
.content {
  min-height: 80vh;
  padding: 20px;
}
</style>