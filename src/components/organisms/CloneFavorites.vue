<script setup>
import WishlistCard from '../molecules/WishlistCard.vue';

// --- Resimleri Import Et ---
import fav1 from '@/assets/fav1.jpg';
import fav2 from '@/assets/fav2.jpg';

const wishlistItems = [
  { 
    id: 1, 
    image: fav1, 
    title: 'Toyota baggy jean', 
    price: '2.990,00 TL' 
  },
  { 
    id: 2, 
    image: fav2, 
    title: 'Yazılı Süveter', 
    price: '1.790,00 TL' 
  }
];
</script>

<template>
  <div class="favorites-container">
    
    <div class="fav-header">
      
      <span class="tab inactive">Sepet (1)</span>
      
      <span class="tab active tab-stacked">
        İstek listesi <br> 
        (2)
      </span>
      
      <button class="icon-btn">
        <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
          <path d="M12 20h9M16.5 3.5a2.121 2.121 0 0 1 3 3L7 19l-4 1 1-4L16.5 3.5z"/>
        </svg>
      </button>
      
      <button class="icon-btn">
        <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><line x1="18" y1="6" x2="6" y2="18"></line><line x1="6" y1="6" x2="18" y2="18"></line></svg>
      </button>

    </div>

    <div class="products-grid">
      <WishlistCard 
        v-for="item in wishlistItems"
        :key="item.id"
        :image="item.image"
        :title="item.title"
        :price="item.price"
      />
    </div>

  </div>
</template>

<style scoped>
.favorites-container {
  background-color: white;
  min-height: auto;
  font-family: 'Helvetica Neue', Helvetica, Arial, sans-serif;
  width: 100%;
  max-width: 500px; 
  margin: 0 auto;
  border-left: none; 
  border-right: none;
  box-shadow: 0 0 20px rgba(0, 0, 0, 0.15);
  padding-bottom: 300px; 
}

/* --- HEADER DÜZENLEME --- */
.fav-header {
  display: flex;
  justify-content: space-around; 
  align-items: center;
  padding: 15px 18px 15px 22px; 
  border-bottom: none; 
  border-top: 1px solid #eee;
}

.tab {
  cursor: pointer;
  white-space: nowrap;
  flex-shrink: 0; 
}

.tab.active {
  font-size: 1.1rem;
  font-weight: bold;
  color: #000;
  text-align: center;
  line-height: 1.2; 
}

.tab.inactive {
  font-size: 1.1rem;
  font-weight: normal;
  color: #999;
  padding-top: 15px; 
}

.tab-stacked {
  display: block; 
  margin-top: 0;
}

.icon-btn {
  background: none;
  border: none;
  cursor: pointer;
  padding: 0;
  color: #000;
  width: 24px;
  height: 24px;
  flex-shrink: 0;
}
.icon-btn svg {
    width: 100%;
    height: 100%;
}
/* --- HEADER DÜZENLEME SONU --- */

/* GRID */
.products-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 0; 
  padding: 0;
  border-top: 1px solid #eee; 
}

/* KART AYARLARI */
:deep(.wishlist-card) {
  background-color: white; 
  padding: 15px 0;
  border-right: 1px solid #eee;
  border-bottom: 1px solid #eee;
  margin: 0; 
}

:deep(.image-box) {
    aspect-ratio: 3/4;
}

:deep(.info-box) {
    padding: 0 10px; 
}

:deep(.add-btn) {
    margin: 10px 10px 0 10px; 
    width: auto;
    font-size: 0.95rem; 
    border: 2px solid #e5e5e5; 
    padding: 14px 20px; 
}

/* MOBİL UYUM */
@media (max-width: 768px) {
  .favorites-container { max-width: 100%; border: none; }
  .fav-header {
    padding: 15px 5px; 
  }
  .products-grid {
    grid-template-columns: 1fr;
  }
}
</style>