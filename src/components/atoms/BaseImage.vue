<script setup>
defineProps(['src', 'alt']);
</script>

<template>
  <div class="img-wrapper">
    <img :src="src" :alt="alt" loading="lazy" />
  </div>
</template>

<style scoped>
.img-wrapper {
  width: 100%;
  height: 100%;
  background-color: #f5f5f5; /* Resim yüklenirken gri dursun */
  overflow: hidden;
}

.img-wrapper img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
  transition: transform 0.3s ease;
}

.img-wrapper:hover img {
  transform: scale(1.03); /* Hafif zoom efekti her resimde olsun */
}
</style>