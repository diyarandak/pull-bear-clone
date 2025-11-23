<script setup>
import ProductGallery from '../molecules/ProductGallery.vue';
import ProductInfoRight from '../molecules/ProductInfoRight.vue';

import img1 from '@/assets/urun1.jpg';
import img2 from '@/assets/urun2.jpg';
import img3 from '@/assets/urun3.jpg';
import img4 from '@/assets/urun4.jpg';
import img5 from '@/assets/urun5.jpg';
import img6 from '@/assets/urun6.jpg';
import img7 from '@/assets/urun7.jpg';

const productData = {
  title: 'Kahverengi Toyota kapüşonlu sweatshirt',
  price: '1.790,00 TL',
  desc: 'Kanguru cepli, önü yama detaylı, arkası yazılı ve uzun kollu kahverengi kapüşonlu sweatshirt.',
  images: [img1, img2, img3, img4, img5, img6, img7]
};

const leftMenu = [
  'Ref. 3550521700 - Kahverengi',
  'İçerik ve bakım',
  'Mağazada stok durumu',
  'Kargolar ve iadeler'
];
</script>

<template>
  <div class="product-page-layout">
    
    <div class="col-left">
      <div class="bottom-menu-wrapper">
        <div class="ref-section">
          <span class="ref-text">{{ leftMenu[0] }}</span>
          <button class="copy-btn">
            <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
              <rect x="9" y="9" width="13" height="13" rx="2" ry="2"></rect>
              <path d="M5 15H4a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h9a2 2 0 0 1 2 2v1"></path>
            </svg>
            Kopyala
          </button>
        </div>
        
        <ul class="info-list">
          <li v-for="(item, i) in leftMenu.slice(1)" :key="i" class="menu-item">
            {{ item }}
            <span class="arrow">></span>
          </li>
        </ul>
      </div>
    </div>

    <div class="col-center">
      <ProductGallery :images="productData.images" />
    </div>

    <div class="col-right">
      <ProductInfoRight 
        :title="productData.title"
        :price="productData.price"
        :description="productData.desc"
      />
    </div>

  </div>
</template>

<style scoped>
.product-page-layout {
  display: flex;
  padding: 60px 5%; /* Yan boşluklar */
  gap: 40px;
  background: white;
  max-width: 1400px; 
  margin: 0 auto;
  align-items: stretch; 
}

/* SÜTUN 1: SOL MENÜ */
.col-left {
  width: 25%;
  display: flex;
  flex-direction: column;
  justify-content: flex-end; 
  padding-bottom: 5px;
}

/* SÜTUN 2: GALERİ */
.col-center {
  width: 40%;
}

/* SÜTUN 3: SAĞ BİLGİ */
.col-right {
  width: 35%;
  padding-left: 40px;
  display: flex;
  flex-direction: column;
  justify-content: center; 
}

/* MENÜ DETAYLARI */
.bottom-menu-wrapper {
  width: 100%;
}

/* --- REF SECTION DÜZELTİLDİ --- */
.ref-section {
  display: flex; 
  align-items: center; 
  justify-content: space-between; 
  
  /* DÜZELTME 1: Tüm satırlarla aynı dikey mesafeyi oluşturmak için ayarlandı */
  padding: 0 0 15px 0; /* Menü item padding'i ile aynı */
  border-bottom: 1px solid #eee;
  margin-bottom: 0; /* ÖNEMLİ: Bu, fazla mesafeyi kaldırır */
}

.ref-text {
  font-weight: normal;
  font-size: 0.9rem;
  color: #000;
  white-space: nowrap;
  flex-shrink: 0;
}

.copy-btn {
  background: none;
  border: none;
  padding: 0;
  display: flex;
  align-items: center;
  gap: 5px;
  font-size: 0.85rem;
  text-decoration: underline;
  cursor: pointer;
  color: #333;
  transition: opacity 0.2s;
}

.copy-btn:hover {
  opacity: 0.7;
}
/* --- REF SECTION DÜZELTİLDİ SONU --- */

.info-list {
  list-style: none;
  padding: 0;
  margin: 0; /* ÖNEMLİ: Tarayıcı varsayılan margin'i kaldırır */
  border-top: none;
}

.menu-item {
  /* DÜZELTME 2: Tüm satırların aynı hizada olması için bu padding değeri önemli */
  padding: 15px 0; 
  border-bottom: 1px solid #eee;
  cursor: pointer;
  color: #000;
  font-size: 0.85rem;
  display: flex;
  justify-content: space-between;
}

.arrow { color: #999; }

/* Mobil */
@media (max-width: 1024px) {
  .product-page-layout { flex-direction: column; padding: 20px; align-items: flex-start; }
  .col-left, .col-center, .col-right { width: 100%; padding: 0; margin-bottom: 30px; }
  .col-left { order: 3; justify-content: flex-start; }
  .col-center { order: 1; }
  .col-right { order: 2; padding-left: 0; }
}
</style>