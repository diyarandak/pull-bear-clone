<script setup>
import { ref } from 'vue';
import BaseImage from '../atoms/BaseImage.vue';
import BasePrice from '../atoms/BasePrice.vue';

const props = defineProps({
  image: String,
  title: String,
  price: String
});

const isFavorite = ref(false);

const toggleFavorite = () => {
  isFavorite.value = !isFavorite.value;
};
</script>

<template>
  <div class="product-card">
    
    <div class="image-wrapper">
      <BaseImage :src="image" :alt="title" />
    </div>

    <div class="info-wrapper">
      <div class="top-row">
        <span class="title">{{ title }}</span>
        
        <button class="heart-btn" @click.stop="toggleFavorite">
          <svg v-if="!isFavorite" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
            <path d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78z"></path>
          </svg>
          <svg v-else width="18" height="18" viewBox="0 0 24 24" fill="#d32f2f" stroke="#d32f2f" stroke-width="1.5">
            <path d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78z"></path>
          </svg>
        </button>
      </div>
      
      <BasePrice :price="price" />
    </div>

  </div>
</template>

<style scoped>
.product-card {
  width: 100%;
  font-family: 'Helvetica Neue', Helvetica, Arial, sans-serif;
  cursor: pointer;
}

.image-wrapper {
  width: 100%;
  /* Resim oranı: Geniş ve ferah (3/4) */
  aspect-ratio: 3/4;
  margin-bottom: 12px;
  overflow: hidden;
  background-color: #f0f0f0;
}

.info-wrapper { 
  padding: 0 2px; 
}

.top-row {
  display: flex;
  justify-content: space-between;
  align-items: flex-start; /* Başlık ve kalp üstten hizalı */
  margin-bottom: 4px;
}

.title {
  font-size: 0.8rem;
  color: #333;
  line-height: 1.3;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  max-width: 85%; /* Kalp ikonuna yer kalsın */
}

.heart-btn {
  background: none;
  border: none;
  padding: 0;
  cursor: pointer;
  color: #333;
  display: flex;
  align-items: center;
}
</style>