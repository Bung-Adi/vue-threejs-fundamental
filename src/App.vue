<script setup>
import ThreeCanvas from './components/ThreeCanvas.vue'
</script>

<template>
  <main>
    <ThreeCanvas />
  </main>
</template>

<style>
/* Reset margins so the canvas fills the whole screen */
body, html {
  margin: 0;
  padding: 0;
  overflow: hidden; /* Prevents scrollbars */
  background-color: #0b0e14;
}
</style>