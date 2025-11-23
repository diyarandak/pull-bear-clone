<script setup>
defineProps(['text']);
</script>

<template>
  <h4 class="footer-heading">{{ text }}</h4>
</template>

<style scoped>
.footer-heading {
  font-size: 0.99rem;
  font-weight: 700;
  margin-bottom: 30px;
  color: #000;
  font-family: 'Helvetica Neue', Helvetica, Arial, sans-serif;
  letter-spacing: 0.3px;
}
</style>