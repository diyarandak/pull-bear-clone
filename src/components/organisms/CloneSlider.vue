<script setup>
import ProductCard from '../molecules/ProductCard.vue';

// --- RESİMLERİ IMPORT ET ---
import s1 from '@/assets/slider1.jpg';
import s2 from '@/assets/slider2.jpg';
import s3 from '@/assets/slider3.jpg';
import s4 from '@/assets/slider4.jpg';
import s5 from '@/assets/slider5.jpg';
import s6 from '@/assets/slider6.jpg';
import s7 from '@/assets/slider7.jpg';
import s8 from '@/assets/slider8.jpg';
import s9 from '@/assets/slider9.jpg';
import s10 from '@/assets/slider10.jpg';

const products = [
  { id: 1, img: s1, title: 'Kapüşonlu soluk efektli ceket', price: '2.490,00 TL' },
  { id: 2, img: s2, title: 'Suni yünlü suni deri ceket', price: '2.990,00 TL' },
  { id: 3, img: s3, title: 'Kombin çift taraflı ceket', price: '2.490,00 TL' },
  { id: 4, img: s4, title: 'Kapüşonlu, ısıyla mühürlenmiş ceket', price: '2.790,00 TL' },
  { id: 5, img: s5, title: 'Kapüşonlu, ısıyla mühürlenmiş ceket', price: '2.790,00 TL' },
  { id: 6, img: s6, title: 'Suni yünlü kombin ceket', price: '2.490,00 TL' },
  { id: 7, img: s7, title: 'Suni yünlü kombin ceket', price: '2.490,00 TL' },
  { id: 8, img: s8, title: 'STWD Dolgulu Ceket', price: '2.290,00 TL' },
  { id: 9, img: s9, title: 'STWD Kanguru Ceket', price: '1.790,00 TL' },
  { id: 10, img: s10, title: 'STWD Eşofman Altı', price: '1.190,00 TL' },
];
</script>

<template>
  <div class="slider-section">
    
    <h2 class="section-title">Sana özel önerimiz</h2>

    <div class="slider-container">
      <ProductCard 
        v-for="product in products" 
        :key="product.id"
        :image="product.img"
        :title="product.title"
        :price="product.price"
      />
      <div class="spacer"></div>
    </div>

  </div>
</template>

<style scoped>
.slider-section {
  /* Slider'ın kenar boşlukları */
  padding: 40px 0 40px 40px; 
  font-family: 'Helvetica Neue', Helvetica, Arial, sans-serif;
  background-color: white;
}

.section-title {
  font-size: 1.1rem;
  font-weight: 700;
  margin-bottom: 25px;
  color: #000;
}

.slider-container {
  display: flex;
  gap: 15px;
  overflow-x: auto; /* Yatay kaydırma */
  padding-bottom: 20px;
  scroll-behavior: smooth;
  /* DÜZELTME: Kartların uzamasını engellemek için üstten hizalıyoruz */
  align-items: flex-start; 
}

/* Scrollbar Gizleme */
.slider-container::-webkit-scrollbar { display: none; }
.slider-container { -ms-overflow-style: none; scrollbar-width: none; }

.spacer {
  min-width: 25px;
}

/* --- KRİTİK DÜZELTME --- */
/* Sadece bu slider içindeki ProductCard'lara özel ayar yapıyoruz */
:deep(.product-card) {
  min-width: 280px; /* Kartlara sabit genişlik verdik */
  max-width: 280px;
  flex-shrink: 0;   /* Sıkışmalarını engelledik */
}

/* Resim oranını da burada garantiye alalım */
:deep(.image-wrapper) {
  aspect-ratio: 3/4 !important;
  background-color: #f5f5f5;
}
</style>