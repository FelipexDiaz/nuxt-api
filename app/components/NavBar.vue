<template>
  <v-app-bar color="primary" dark app class="pb-2.5">
    <v-toolbar-title>Mi Sitio</v-toolbar-title>
    <v-spacer></v-spacer>

    <v-btn text>
      <NuxtLink to="/" class="text-white no-underline">Inicio</NuxtLink>
    </v-btn>
    <v-btn text>
      <NuxtLink to="/users" class="text-white no-underline">Usuarios</NuxtLink>
    </v-btn>
    <v-btn text>
      <NuxtLink to="/about" class="text-white no-underline">Acerca de</NuxtLink>
    </v-btn>
    <v-btn text>
      <NuxtLink to="/contact" class="text-white no-underline">Contacto</NuxtLink>
    </v-btn>
  </v-app-bar>
</template>


<script setup>
// No se necesita código adicional
</script>

<style>
.no-underline {
  text-decoration: none;
}
</style>

