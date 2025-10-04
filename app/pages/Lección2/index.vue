<script setup>
import { reactive, ref } from 'vue'
definePageMeta({ alias: ['/leccion2'] })

const counter = reactive({ count: 0 })
const message = ref('¡Max Verstappen el mejor piloto del mundo!')
</script>

<template>
  <h1>{{ message }}</h1>
  <p>Count is: {{ counter.count }}</p>
</template>