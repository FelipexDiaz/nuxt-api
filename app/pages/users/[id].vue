<template>
  <div>
    <v-card class="pa-4" elevation="2" v-if="user">
      <h2>{{ user.name }}</h2>
      <p><strong>Username:</strong> {{ user.username }}</p>
      <p><strong>Email:</strong> {{ user.email }}</p>
      <p><strong>Teléfono:</strong> {{ user.phone }}</p>
      <p><strong>Sitio web:</strong> <a :href="'http://' + user.website" target="_blank">{{ user.website }}</a></p>

      <v-divider class="my-3" />
      <h3>Dirección</h3>
      <p>{{ user.address.street }}, {{ user.address.city }}</p>

      <v-btn to="/users" class="mt-4">Volver</v-btn>
    </v-card>

    <div v-else-if="error">
      <p>No se pudo cargar el usuario: {{ error.message }}</p>
    </div>

    <div v-else>
      <p>Cargando...</p>
    </div>
  </div>
</template>

<script setup>
const route = useRoute()
const { data: user, error } = await useFetch(`https://jsonplaceholder.typicode.com/users/${route.params.id}`)
</script>
