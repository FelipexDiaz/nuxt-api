<template>
<v-app class="d-flex flex-column fill-height">
    <!-- Barra de navegación -->
    <NavBar />

    <!-- Contenido principal -->
<v-main class="pa-4" style="min-height: calc(100vh - 128px)">
  <NuxtPage />
</v-main>


    <!-- Pie de página  -->
    <Footer />
  </v-app>
</template>

<script setup>
// Importa el componente NavBar si no está registrado globalmente
import NavBar from '~/components/NavBar.vue'
import Footer from '~/components/Footer.vue'
</script>
