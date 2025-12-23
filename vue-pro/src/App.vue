<template>
  <div class="app">
    <h1>Composants Vue</h1>

    <Counter
      title="Compteur enfant"
      @change="handleChange"
    />

    <p>Valeur reçue du composant : {{ lastValue }}</p>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import Counter from './components/Counter.vue'

const lastValue = ref(0)

function handleChange(value) {
  lastValue.value = value
}
</script>

<style scoped>
.app {
  padding: 2rem;
}
</style>
