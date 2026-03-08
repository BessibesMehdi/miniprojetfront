<script setup>
import ListeMedicament from './components/ListeMedicament.vue'
</script>

<template>
  <div class="page-de-garde">
    <header class="haut">
      <h1>Bienvenue dans votre pharmacie</h1>
    </header>
    <main>
      <ListeMedicament>
      </ListeMedicament>
    </main>
  </div>
</template>

<style>
body {
  margin: 0;
  /* Dégradé */
  background: linear-gradient(135deg, #1b3a26 0%, #e8f5e9 100%);
  background-attachment: fixed;
  color: #2c3e50; 
}
</style>

<style scoped>
.page-de-garde {
  max-width: 1000px;
  margin: 0 auto;
  padding: 40px 20px;
  font-family: Arial, sans-serif;
  min-height: 100vh;
}

.haut {
  text-align: center;
  margin-bottom: 30px;
}

.haut h1 {
  color: #151d1d;
  margin: 0;
  background-color: #ffffff;
  display: inline-block;
  padding: 15px 40px;
  border-radius: 12px;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.05);
}
</style>
