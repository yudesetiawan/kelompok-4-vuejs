<template>
  <nav class="navbar">
    <h2>Store Baju</h2>
    <div class="menu">
      <router-link to="/">Home</router-link>
      <router-link to="/store">Store</router-link>
    </div>
  </nav>
</template>

<style scoped>
.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 15px;
  background: #222;
  color: white;
}
.menu a {
  color: white;
  margin-left: 15px;
  text-decoration: none;
}
.menu a.router-link-active {
  font-weight: bold;
  text-decoration: underline;
}
</style>