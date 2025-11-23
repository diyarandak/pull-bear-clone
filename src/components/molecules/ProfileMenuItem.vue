<script setup>
defineProps({
  text: String
});
</script>

<template>
  <div class="menu-item">
    
    <div class="icon-slot" v-if="$slots.icon">
      <slot name="icon"></slot>
    </div>

    <span class="menu-text">{{ text }}</span>

    <div class="arrow-icon">
      <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><polyline points="9 18 15 12 9 6"></polyline></svg>
    </div>

  </div>
</template>

<style scoped>
.menu-item {
  display: flex;
  align-items: center;
  padding: 22px 0; /* Biraz daha yüksek satırlar */
  border-bottom: 1px solid #eee;
  cursor: pointer;
  transition: background-color 0.2s;
  width: 100%; /* Tam genişlik */
}

.menu-item:hover {
  background-color: #f9f9f9;
}

.icon-slot {
  margin-right: 15px;
  display: flex;
  align-items: center;
  color: #000;
}

.menu-text {
  flex-grow: 1;
  font-family: 'Helvetica Neue', Helvetica, Arial, sans-serif;
  font-size: 1.05rem; /* Yazı biraz daha büyük */
  color: #000;
}

.arrow-icon {
  color: #000;
}
</style>