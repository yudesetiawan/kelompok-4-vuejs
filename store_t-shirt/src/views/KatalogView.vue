<template>
  <div class="katalog">
    <h2>Koleksi Baju Kami</h2>
    <div class="grid-produk">
      <div v-for="item in produk" :key="item.id" class="card">
        <div class="placeholder-img">Baju {{ item.nama }}</div>
        <h3>{{ item.nama }}</h3>
        <p>Harga: Rp {{ item.harga }}</p>
        <button>Tambah ke Keranjang</button>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      produk: [
        { id: 1, nama: "Kaos Polos Oversize", harga: "150.000" },
        { id: 2, nama: "Kemeja Flanel", harga: "250.000" },
        { id: 3, nama: "Jaket Denim", harga: "450.000" },
        { id: 4, nama: "Celana Chino", harga: "300.000" }
      ]
    }
  }
}
</script>

<style scoped>
.katalog { padding: 40px; }
.grid-produk {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap: 20px;
}
.card {
  border: 1px solid #ddd;
  padding: 15px;
  text-align: center;
  border-radius: 8px;
}
.placeholder-img {
  height: 150px;
  background: #eee;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 10px;
}
button {
  background: #28a745;
  color: white;
  border: none;
  padding: 8px;
  cursor: pointer;
  width: 100%;
}
</style>