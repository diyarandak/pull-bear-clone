<script setup>
defineProps(['price']);
</script>

<template>
  <span class="base-price">{{ price }}</span>
</template>

<style scoped>
.base-price {
  font-size: 0.9rem;
  font-weight: 700; /* Kalın */
  color: #000;
  font-family: 'Helvetica Neue', Helvetica, Arial, sans-serif;
}
</style>