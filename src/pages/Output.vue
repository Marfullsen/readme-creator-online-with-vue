<script setup>
import { useRouter } from 'vue-router'
const router = useRouter()
function back() { router.push('/') }
</script>

<template>
  <main class="redirect-page">
    <h1>Your README workspace is ready</h1>
    <button type="button" @click="back">Open editor</button>
  </main>
</template>

<style scoped>
.redirect-page { min-height: 100vh; display: grid; place-content: center; gap: 18px; text-align: center; }
button { justify-self: center; height: 42px; border: 0; border-radius: 9px; padding: 0 18px; background: #5b5ce2; color: white; font-weight: 700; cursor: pointer; }
</style>
