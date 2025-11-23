<script setup>
import BaseInput from '../atoms/BaseInput.vue';
import BaseButton from '../atoms/BaseButton.vue';
</script>

<template>
  <div class="search-molecule">
    <BaseInput placeholder="Ürün ara..." />
    <BaseButton text="Ara" type="primary" />
  </div>
</template>

<style scoped>
.search-molecule {
  display: flex;
  gap: 10px;
  align-items: center;
}
</style>