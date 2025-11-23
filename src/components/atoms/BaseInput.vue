<script setup>
defineProps(['placeholder', 'type']);
defineEmits(['update:modelValue']);
</script>

<template>
  <input 
    :type="type || 'text'" 
    :placeholder="placeholder"
    class="base-input"
    @input="$emit('update:modelValue', $event.target.value)"
  />
</template>

<style scoped>
.base-input {
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
  width: 100%;
  box-sizing: border-box; /* Kutunun taşmasını engeller */
}
</style>