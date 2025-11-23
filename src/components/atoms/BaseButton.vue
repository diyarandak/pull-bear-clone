<script setup>
defineProps(['text', 'type']); // type: primary, secondary vb.
</script>

<template>
  <button :class="['base-btn', type]">
    {{ text }}
  </button>
</template>

<style scoped>
.base-btn {
  padding: 10px 20px;
  border: none;
  cursor: pointer;
  border-radius: 4px;
  font-weight: bold;
}
.primary { background-color: #3498db; color: white; }
.secondary { background-color: #2ecc71; color: white; }
.danger { background-color: #e74c3c; color: white; }
</style>