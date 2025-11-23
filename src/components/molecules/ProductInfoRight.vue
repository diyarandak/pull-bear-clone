<script setup>
import { ref } from 'vue';
defineProps(['title', 'price', 'description']);

// Durum Yönetimi
const isExpanded = ref(false);
const selectedSize = ref('Bir beden seç');
const sizes = ['XS', 'S', 'M', 'L', 'XL'];
const isFav = ref(false);

const toggleDropdown = () => {
  isExpanded.value = !isExpanded.value;
};

const selectSize = (size) => {
  selectedSize.value = size;
  isExpanded.value = false;
};

const toggleFav = () => {
  isFav.value = !isFav.value;
};
</script>

<template>
  <div class="info-container">
    
    <div class="header-row">
      <h1 class="product-title">{{ title }}</h1>
      
      <button class="fav-btn" @click="toggleFav">
        <svg 
          width="26" 
          height="26" 
          viewBox="0 0 24 24" 
          :fill="isFav ? '#000' : 'none'" 
          :stroke="isFav ? '#000' : 'currentColor'" 
          stroke-width="1.5">
          <path d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78z"></path>
        </svg>
      </button>
    </div>

    <div class="product-price">{{ price }} TL</div>

    <p class="product-desc">{{ description }}</p>
    <div class="model-info">Model: Boyu 182 cm ve M beden</div>

    <div class="tags">
      <span class="tag">İş birlikleri</span>
      <span class="tag">Desenli</span>
    </div>

    <div class="color-select">
      <div class="color-box selected"></div>
    </div>

    <div class="size-links">
      <a href="#">Ölçüleri görüntüle</a>
      <a href="#">Bedenimi bul</a>
    </div>

    <div class="size-selector">
      <div 
        class="custom-dropdown" 
        :class="{ 'expanded': isExpanded }"
      >
        <div class="dropdown-header" @click="toggleDropdown">
          <span :class="{ 'selected': selectedSize !== 'Bir beden seç'}">{{ selectedSize }}</span>
          <div class="dropdown-arrow">
            <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
              <polyline v-if="isExpanded" points="18 15 12 9 6 15"></polyline>
              <polyline v-else points="6 9 12 15 18 9"></polyline>
            </svg>
          </div>
        </div>

        <ul v-if="isExpanded" class="option-list">
          <li 
            v-for="size in sizes" 
            :key="size"
            class="option-item"
            @click="selectSize(size)"
          >
            {{ size }}
          </li>
        </ul>
      </div>
    </div>
    <div class="action-buttons">
      <button class="btn secondary">Stil</button>
      <button class="btn primary">Ekle</button>
    </div>

  </div>
</template>

<style scoped>
/* ... (Önceki stiller) ... */

.color-select {
  margin-bottom: 40px;
}
.color-box {
  /* 👇 DÜZELTME 1: Boyut %10 küçültüldü (25px -> 22.5px) */
  width: 17px;
  height: 17px;
  background-color: #a0522d;
  border: 1px solid #ccc;
  outline: 1px solid #000;
  outline-offset: 3px;
  /* 👇 DÜZELTME 2: Opaklık %10 azaltıldı (1.0 -> 0.9) */
  opacity: 0.9;
}

/* ... (Diğer tüm stiller burada devam eder) ... */

/* Geri kalan tüm stiller (sabit kalması istenenler) */
.info-container {
  font-family: 'Helvetica Neue', Helvetica, Arial, sans-serif;
  max-width: 4000px; 
  margin-top: -60px; 
}

.header-row {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 12px;
}

.product-title {
  font-size: 1.1rem;
  font-weight: 700; 
  margin: 0;
  line-height: 1.3;
  color: #000;
  max-width: 90%;
}

.fav-btn {
  background: none;
  border: none;
  cursor: pointer;
  padding: 0;
  color: #000;
}

.product-price {
  font-size: 1.1rem;
  font-weight: 700;
  margin-bottom: 30px;
  color: #000;
}

.product-desc {
  font-size: 1.012rem;
  color: #333;
  margin-bottom: 20px;
  line-height: 1.6;
}

.model-info {
  font-size: 1.012rem;
  color: #333;
  margin-bottom: 30px;
}

.tags {
  display: flex;
  gap: 10px;
  margin-bottom: 30px;
}

.tag {
  border: 1px solid #e5e5e5;
  padding: 8px 14px;
  font-size: 0.88rem; 
  color: #555;
  background-color: #fff;
}

.size-links {
  display: flex;
  justify-content: space-between;
  margin-bottom: 12px;
}
.size-links a {
  font-size: 0.85rem;
  color: #000;
  text-decoration: underline;
}

/* --- CUSTOM DROPDOWN STYLES --- */

.size-selector {
  position: relative;
  margin-bottom: 25px;
}

.custom-dropdown {
  width: 100%;
  position: relative;
  border: 1px solid #000;
  border-radius: 0;
  cursor: pointer;
  background: white;
  box-sizing: border-box;
}

.dropdown-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 18px;
  font-size: 0.95rem;
  font-weight: 500;
}

.dropdown-header span.selected {
  font-weight: 500;
}

.dropdown-arrow {
  color: #000;
}

.option-list {
  list-style: none;
  padding: 0;
  margin: 0;
  position: absolute;
  top: 100%;
  left: -1px;
  width: calc(100% + 2px);
  z-index: 10;
  background: white;
  border: 1px solid #000;
  border-top: none;
  box-sizing: border-box;
}

.option-item {
  padding: 15px 18px;
  font-size: 0.95rem;
  border-bottom: 1px solid #eee;
  transition: background-color 0.2s;
}

.option-item:last-child {
  border-bottom: none;
}

.option-item:hover {
  background-color: #f5f5f5;
  font-weight: 700;
}

/* --- ACTION BUTTONS STYLES --- */

.action-buttons {
  display: flex;
  gap: 15px;
}

.btn {
  flex: 1;
  padding: 18.5px;
  border: 1px solid #000;
  font-size: 0.95rem;
  text-transform: none; 
  cursor: pointer;
  font-weight: 400; 
  border-radius: 0;
  letter-spacing: 0.5px;
}

.secondary {
  background-color: white;
  color: #000;
}

.primary {
  background-color: #000;
  color: white;
}
</style>