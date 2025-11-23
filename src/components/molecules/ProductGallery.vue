<script setup>
import { ref, watch } from 'vue';

const props = defineProps(['images']);
const activeImage = ref(props.images[0]);

watch(() => props.images, (newImages) => {
  if (newImages && newImages.length > 0) {
    activeImage.value = newImages[0];
  }
});
</script>

<template>
  <div class="gallery-wrapper">
    <div class="thumbs-col">
      <div 
        v-for="(img, index) in images" 
        :key="index" 
        class="thumb-box"
        :class="{ active: activeImage === img }"
        @mouseover="activeImage = img"
      >
        <img :src="img" alt="Thumbnail" />
      </div>
    </div>

    <div class="main-img-col">
      <img :src="activeImage" alt="Product Main" class="main-img" />
    </div>
  </div>
</template>

<style scoped>
.gallery-wrapper {
  display: flex;
  gap: 6px;
  align-items: stretch; 
}

/* THUMBNAILS */
.thumbs-col {
  display: flex;
  flex-direction: column;
  gap: 6px;
  width: 55px; 
  flex-shrink: 0;
  overflow-y: auto; 
  scrollbar-width: none; 
  -ms-overflow-style: none; 
}
.thumbs-col::-webkit-scrollbar { display: none; }

.thumb-box {
  width: 100%;
  aspect-ratio: 3/4;
  cursor: pointer;
  /* 👇 DÜZELTME 1: İLK SOLUKLUĞU GİDERMEK İÇİN OPACITY YÜKSELTİLDİ 👇 */
  opacity: 1.0; 
  transition: opacity 0.2s;
  flex-shrink: 0;
}

.thumb-box:hover, .thumb-box.active {
  opacity: 1;
}

.thumb-box img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: top;
  display: block;
}

/* BÜYÜK RESİM */
.main-img-col {
  flex-grow: 1;
  background-color: #f5f5f5;
  position: relative;
}

.main-img {
  width: 100%;
  /* DÜZELTME 2: Resimlerin konteynır dışına taşmaması için width: 100% ve aspect-ratio korunuyor */
  height: auto; 
  aspect-ratio: 2/3; 
  
  object-fit: cover;
  object-position: top center;
  display: block;
}
</style>