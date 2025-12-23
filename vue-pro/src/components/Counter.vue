<template>
    <div class="counter">
        <h2>{{ title }}</h2>
        <p>Valeur : {{ count }}</p>
        <button @click="increment">+</button>
    </div>
</template>

<script setup>
import { ref } from 'vue'

defineProps({
    title: String
})

const emit = defineEmits(['change'])

const count = ref(0)

function increment() {
    count.value++
    emit('change', count.value)
}
</script>

<style scoped>
.counter {
    border: 1px solid #ccc;
    padding: 1rem;
    margin-top: 1rem;
}
</style>
