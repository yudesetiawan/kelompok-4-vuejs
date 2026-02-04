<template>
  <nav class="navbar">
    <h1>FashionStore</h1>
    <div>
      <router-link to="/">Home</router-link> |
      <router-link to="/katalog">Katalog</router-link>
    </div>
  </nav>
</template>

<style scoped>
  .navbar { background: #333; color: white; padding: 1rem; display: flex; justify-content: space-between; }
  a { color: white; margin-left: 10px; text-decoration: none; }
</style>