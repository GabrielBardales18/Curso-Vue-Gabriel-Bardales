<script setup>
import { onMounted } from 'vue'
definePageMeta({ alias: ['/leccion15'] })

let confetti

function showConfetti() {
  if (confetti) {
    confetti.addConfetti()
  }
}

onMounted(async () => {
  const { default: JSConfetti } = await import('js-confetti')
  confetti = new JSConfetti()
})
</script>

<template>
  <h1 @click="showConfetti">🎉 Listooooo! (presioname)</h1>
</template>

<style>
h1 {
  text-align: center;
  cursor: pointer;
  margin-top: 3em;
  font-family: var(--font-script);
  font-size: 3rem;
  font-weight: 600;
  background: linear-gradient(90deg, var(--primary-dark), var(--primary-blue), var(--emerald));
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
  transition: all 0.3s ease;
}

h1:hover {
  transform: scale(1.05);
  text-shadow: 0 4px 8px rgba(59, 130, 246, 0.3);
}
</style>