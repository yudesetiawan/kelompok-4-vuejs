<template>
  <section class="home">
    <h1>Selamat Datang di Store Baju</h1>
    <p>
      Website ini dibuat oleh <b>Kelompok 4 Vue.js</b>  
      untuk menampilkan katalog baju sederhana menggunakan Vue 3.
    </p>

    <router-link to="/store" class="btn">
      Lihat Koleksi Baju
    </router-link>
  </section>
</template>

<style scoped>
.home {
  text-align: center;
  margin-top: 60px;
}

.home h1 {
  font-size: 32px;
  margin-bottom: 15px;
}

.home p {
  font-size: 16px;
  color: #555;
  margin-bottom: 25px;
}

.btn {
  padding: 12px 20px;
  background: #222;
  color: white;
  text-decoration: none;
  border-radius: 6px;
}
.btn:hover {
  background: #444;
}
</style>