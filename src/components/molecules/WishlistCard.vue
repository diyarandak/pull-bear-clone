<script setup>
defineProps({
  image: String,
  title: String,
  price: String
});
</script>

<template>
  <div class="wishlist-card">
    
    <div class="image-box">
      <img :src="image" :alt="title" />
      <button class="heart-icon">
        <svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor" stroke="currentColor" stroke-width="0">
          <path d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z"/>
        </svg>
      </button>
    </div>

    <div class="info-box">
      <h3 class="title">{{ title }}</h3>
      <div class="price">{{ price }}</div>
    </div>

    <button class="add-btn">Sepetime ekle</button>

  </div>
</template>

<style scoped>
.wishlist-card {
  font-family: 'Helvetica Neue', Helvetica, Arial, sans-serif;
  display: flex;
  flex-direction: column;
}

.image-box {
  position: relative;
  width: 100%;
  aspect-ratio: 2/3; /* Pull&Bear dikey resim oranı */
  background-color: #f5f5f5;
  margin-bottom: 10px;
}

.image-box img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.heart-icon {
  position: absolute;
  top: 10px;
  right: 10px;
  background: none;
  border: none;
  cursor: pointer;
  color: #000; /* Siyah Kalp */
}

.info-box {
  margin-bottom: 15px;
}

.title {
  font-size: 0.85rem;
  font-weight: normal;
  margin: 0 0 5px 0;
  color: #000;
}

.price {
  font-size: 0.9rem;
  font-weight: normal; /* Fiyat kalın değil resimde */
  color: #000;
}

.add-btn {
  width: 100%;
  padding: 12px;
  background-color: white;
  border: 1px solid #e5e5e5;
  color: #000;
  font-size: 0.8rem;
  cursor: pointer;
  transition: border-color 0.2s;
}

.add-btn:hover {
  border-color: #000;
}
</style>