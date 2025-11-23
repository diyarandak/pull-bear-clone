<script setup>
defineProps(['text']);
</script>

<template>
  <li class="footer-link-item">
    <a href="#">{{ text }}</a>
  </li>
</template>

<style scoped>
.footer-link-item {
  list-style: none;
  margin-bottom: 18px;
}

.footer-link-item a {
  text-decoration: none;
  color: #666;
  font-size: 0.935rem;
  font-family: 'Helvetica Neue', Helvetica, Arial, sans-serif;
  transition: color 0.2s;
}

.footer-link-item a:hover {
  color: #000;
}
</style>