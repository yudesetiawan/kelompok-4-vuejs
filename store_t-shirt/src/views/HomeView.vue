<template>
  <div class="home">
    <section class="hero">
      <h1>Selamat Datang di FashionStore</h1>
      <p>Koleksi pakaian tren terbaru 2026 ada di sini.</p>
      <router-link to="/katalog" class="btn-shop">Lihat Katalog</router-link>
    </section>
  </div>
</template>

<style scoped>
.hero {
  text-align: center;
  padding: 100px 20px;
  background-color: #f9f9f9;
}
.btn-shop {
  display: inline-block;
  margin-top: 20px;
  padding: 10px 25px;
  background-color: #333;
  color: white;
  text-decoration: none;
  border-radius: 5px;
}
</style>