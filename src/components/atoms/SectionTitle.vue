<script setup>
defineProps(['text']);
</script>

<template>
  <h2 class="section-title">{{ text }}</h2>
</template>

<style scoped>
.section-title {
  font-size: 1.1rem;
  font-weight: 600;
  margin-bottom: 25px;
  color: #000;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  text-align: center; /* Varsayılan ortalı olsun */
}
</style>