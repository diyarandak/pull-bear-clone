<script setup>
import ProductCard from '../molecules/ProductCard.vue';

// --- GÖRSELLERİ IMPORT ET ---
import t1 from '@/assets/t1.jpg';
import t2 from '@/assets/t2.jpg';
import t3 from '@/assets/t3.jpg';
import t4 from '@/assets/t4.jpg';
import t5 from '@/assets/t5.jpg';
import t6 from '@/assets/t6.jpg';
import t7 from '@/assets/t7.jpg';
import t8 from '@/assets/t8.jpg';

const products = [
  { id: 1, img: t1, title: 'Baggy jean', price: '1.990,00 TL' },
  { id: 2, img: t2, title: 'Çizgili örgü polo tişört', price: '1.790,00 TL' },
  { id: 3, img: t3, title: 'Bol kesim jogger pantolon', price: '1.590,00 TL' },
  { id: 4, img: t4, title: 'Fit detaylı spor eşofman altı', price: '2.290,00 TL' },
  { id: 5, img: t5, title: 'Tailored fit jogger pantolon', price: '1.590,00 TL' },
  { id: 6, img: t6, title: 'Grafik baskılı sweatshirt', price: '1.590,00 TL' },
  { id: 7, img: t7, title: 'Grafik baskılı sweatshirt', price: '1.590,00 TL' },
  { id: 8, img: t8, title: 'Oversize kapüşonlu grafik baskılı sweatshirt', price: '1.690,00 TL' },
];
</script>

<template>
  <div class="new-arrivals-page">
    
    <div class="category-header">
      <h2 class="page-title">Yeni Ürünler</h2>
      
      <div class="filter-btn">
        <span>Filtrele</span>
        <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
          <rect x="3" y="3" width="18" height="18" rx="2" ry="2"></rect>
          <line x1="12" y1="3" x2="12" y2="21"></line>
        </svg>
      </div>
    </div>

    <div class="product-grid">
      <ProductCard 
        v-for="product in products" 
        :key="product.id"
        :image="product.img"
        :title="product.title"
        :price="product.price"
        class="grid-item"
      />
    </div>

  </div>
</template>

<style scoped>
.new-arrivals-page {
  background-color: white;
  min-height: 100vh;
  font-family: 'Helvetica Neue', Helvetica, Arial, sans-serif;
  padding: 60px 40px 30px 40px;
}

/* HEADER ALANI */
.category-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px; 
  padding-bottom: 0;
  
  position: relative;
  height: 40px; 
}

/* BAŞLIK AYARLARI */
.page-title {
  /* DÜZELTME 1: %10 büyütülerek 1.21rem yapıldı */
  font-size: 1.21rem; 
  font-weight: 500; 
  color: #000;
  margin: 0;
  
  position: absolute;
  left: 50%;
  top: 50%;
  transform: translate(-50%, -50%); 
  
  text-align: center;
  white-space: nowrap;
  pointer-events: none;
}

/* FİLTRE BUTONU AYARLARI */
.filter-btn {
  display: flex;
  align-items: center;
  gap: 10px;
  /* DÜZELTME 2: %10 büyütülerek 1.045rem yapıldı */
  font-size: 1.045rem; 
  font-weight: 400;
  color: #000;
  cursor: pointer;
  margin-left: auto;
  z-index: 2;
}

.filter-btn svg {
  /* DÜZELTME 3: İkon boyutu %10 büyütülerek 20px yapıldı */
  width: 20px; 
  height: 20px; 
}

/* GRID YAPISI */
.product-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr); 
  gap: 15px;
  row-gap: 40px;
}

/* Resim ve Kart Ayarları */
:deep(.product-card) {
  min-width: auto !important;
  max-width: 100% !important;
  width: 100%;
}

:deep(.image-wrapper) {
  aspect-ratio: 3/4 !important; 
  background-color: #f0f0f0;
}

:deep(.image-wrapper img) {
  width: 100%;
  height: 100%;
  object-fit: cover; 
  object-position: top center !important;
}

/* MOBİL UYUM */
@media (max-width: 1024px) {
  .product-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 600px) {
  .new-arrivals-page {
    padding: 30px 20px;
  }
  .product-grid {
    grid-template-columns: repeat(2, 1fr);
    gap: 10px;
  }
  .category-header {
    height: auto;
    margin-bottom: 15px;
  }
  .page-title {
    position: static;
    transform: none;
    text-align: left;
    margin-bottom: 0;
    font-size: 1.2rem;
  }
  .filter-btn {
    margin-left: auto;
  }
}
</style>