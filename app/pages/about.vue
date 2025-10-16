<script setup>
import { onMounted, onServerPrefetch } from 'vue'

// 1️⃣ Detectar servidor o cliente en tiempo de ejecución
if (process.server) {
    console.log('🖥️ Esto se ejecuta en el SERVIDOR (Node.js)')
}

if (process.client) {
    console.log('🌐 Esto se ejecuta en el CLIENTE (navegador)')
}

// 2️⃣ Hook exclusivo del servidor
onServerPrefetch(() => {
    console.log('⚙️ onServerPrefetch: solo en el servidor antes de renderizar la página')
})

// 3️⃣ Hook exclusivo del cliente
onMounted(() => {
    console.log('🧭 onMounted: solo en el cliente, después de que la página fue montada')
})

// 4️⃣ Ejemplo de variable de entorno
if (typeof window === 'undefined') {
    console.log('🔒 No existe window → estamos en el servidor')
} else {
    console.log('🌍 window existe → estamos en el cliente')
}
</script>

<template>
    <v-main class="pa-10 flex-grow-1">
    <v-container class="pa-4" fluid>
      <v-card class="mx-auto" max-width="600" outlined>
        <v-card-title class="text-h5">Acerca de</v-card-title>
        <v-card-text>
          <p>Esta es la pagina de Acerca de.</p>
          <p>bla bla bla ...</p>
        </v-card-text>
        <v-card-actions>

        </v-card-actions>
      </v-card>
    </v-container>
  </v-main>
</template>