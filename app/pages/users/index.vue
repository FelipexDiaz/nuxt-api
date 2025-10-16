<template>
  <v-container class="pa-4" fluid>
    <v-card>
      <v-card-title>Usuarios</v-card-title>

      <!-- Loading -->
      <v-progress-linear
        v-if="loading"
        indeterminate
        color="primary"
        class="mb-4"
      ></v-progress-linear>

      <!-- Error -->
      <v-alert v-if="error" type="error" class="mb-4">
        Error al cargar usuarios: {{ error.message }}
      </v-alert>

      <!-- Tabla -->
      <v-data-table
        v-if="!loading && !error"
        :headers="headers"
        :items="users"
        dense
        class="elevation-1"
        loading-text="Cargando usuarios..."
      >
        <template #item.name="{ item }">
          <NuxtLink :to="`/users/${item.id}`">{{ item.name }}</NuxtLink>
        </template>

        <template #item.actions="{ item }">
          <v-btn :to="`/users/${item.id}`" variant="outlined" small>Ver</v-btn>
        </template>
      </v-data-table>

      <!-- Mensaje si no hay usuarios -->
      <div v-if="!loading && !error && users.length === 0" class="pa-4 text-center">
        No hay usuarios para mostrar.
      </div>
    </v-card>
  </v-container>
</template>

<script setup>
import { reactive, ref, onMounted } from 'vue'

// Headers con formato correcto para Vuetify 3
const headers = reactive([
  { title: 'Nombre', align: 'start', key: 'name' },
  { title: 'Email', align: 'start', key: 'email' },
  { title: 'Acciones', align: 'start', key: 'actions' },
])

const users = ref([])      // Inicializamos como array vacío
const loading = ref(true)
const error = ref(null)

onMounted(async () => {
  try {
    users.value = await $fetch('https://jsonplaceholder.typicode.com/users')
  } catch (err) {
    error.value = err
  } finally {
    loading.value = false
  }
})
</script>
