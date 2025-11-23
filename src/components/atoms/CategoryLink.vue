<script setup>
defineProps({
  text: String,
  isBlue: Boolean, // Mavi renkli olması gerekenler için (Örn: Kampanyalar)
  isBold: Boolean  // Kalın olması gerekenler için (Örn: Yeni Ürünler)
});
</script>

<template>
  <li class="cat-item" :class="{ 'blue-text': isBlue, 'bold-text': isBold }">
    {{ text }}
  </li>
</template>

<style scoped>
.cat-item {
  list-style: none;
  font-family: 'Helvetica Neue', Helvetica, Arial, sans-serif;
  font-size: 0.95rem;
  color: #000;
  margin-bottom: 15px;
  cursor: pointer;
  transition: opacity 0.2s;
}

.cat-item:hover {
  opacity: 0.6;
}

.blue-text {
  color: #3b82f6; /* Pull&Bear Mavi tonu */
}

.bold-text {
  font-weight: 700;
}
</style>