<script setup>
import CounterButton from './components/counterButton.vue';
import counterButton from './components/counterButton.vue';
</script>

<template>
  <CounterButton/>
  <CounterButton/>
  <CounterButton/>
  <CounterButton/>
</template>

<style scoped>
.logo {
  height: 6em;
  padding: 1.5em;
  will-change: filter;
  transition: filter 300ms;
}
.logo:hover {
  filter: drop-shadow(0 0 2em #646cffaa);
}
.logo.vue:hover {
  filter: drop-shadow(0 0 2em #42b883aa);
}
</style>
