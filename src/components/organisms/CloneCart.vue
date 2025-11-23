<script setup>
import CartItem from '../molecules/CartItem.vue';
import CartSummary from '../molecules/CartSummary.vue';

// --- GÖRSELLERİ IMPORT ET (Temsili) ---
import cartProductImg from '@/assets/sepet-urun.jpg'; 
import like1Img from '@/assets/like1.jpg';
import like2Img from '@/assets/like2.jpg';
import like3Img from '@/assets/like3.jpg';

// Örnek Sepet Verisi 
const cartData = {
  items: [
    { id: 1, image: cartProductImg, title: 'Kahverengi Toyota kapüşonlu sweatshirt', price: '1.790,00', quantity: 1, size: 'M', color: 'Kahverengi' }
  ],
  totalPrice: '1.790,00' 
};

const recommendations = [like1Img, like2Img, like3Img];
</script>

<template>
  <div class="cart-page">
    
    <div class="cart-header">
      <div class="header-tabs">
        <span class="active">Sepet ({{ cartData.items.length }})</span>
        <span class="inactive">İstek listesi (0)</span>
      </div>
      <div class="header-actions">
        <button class="icon-btn"><svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><path d="M17 3a2.828 2.828 0 1 1 4 4L7.5 20.5 2 22l1.5-5.5L17 3z"/></svg></button>
        <button class="icon-btn"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><line x1="18" y1="6" x2="6" y2="18"></line><line x1="6" y1="6" x2="18" y2="18"></line></svg></button>
      </div>
    </div>
    
    <div class="delivery-info">
      <strong>Siparişini 4 saat içinde mağazadan teslim al</strong>
      <a href="#">Mağazanı seç</a>
    </div>

    <div class="cart-items-list">
      <CartItem 
        v-for="item in cartData.items" 
        :key="item.id"
        :image="item.image"
        :title="item.title"
        :price="item.price"
        :quantity="item.quantity"
        :size="item.size"
        :color="item.color"
      />
    </div>

    <div class="promo-code-section">
      <div class="promo-left">
        <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><circle cx="12" cy="12" r="10"/><line x1="4.93" y1="4.93" x2="19.07" y2="19.07"/></svg>
        <span>Kampanya kodu</span>
      </div>
      <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><polyline points="9 18 15 12 9 6"/></svg>
    </div>

    <div class="recommendations-section">
      <h3>Bunu beğenebilirsin</h3>
      <div class="rec-grid">
        <div class="rec-item" v-for="(img, i) in recommendations" :key="i">
          <img :src="img" alt="Öneri" />
        </div>
      </div>
    </div>
    
    <div class="delivery-benefit-section">
        <span class="benefit-heading">Ücretsiz gönderiden yararlan</span>
        <div class="benefit-content">
            <span class="benefit-text">İndirimsiz ürünlere **209,00 TL** ekle.</span>
            <span class="benefit-info-btn">+ INFO</span>
        </div>
    </div>

    <div class="cart-footer-section">
      <CartSummary :total="cartData.totalPrice" />
    </div>

  </div>
</template>

<style scoped>
.cart-page {
  background: white;
  /* DÜZELTME: Genişlik 600px'ten 500px'e düşürüldü */
  max-width: 500px;
  margin: 0 auto;
  min-height: auto; 
  font-family: 'Helvetica Neue', Helvetica, Arial, sans-serif;
  border-left: 1px solid #eee; border-right: 1px solid #eee;
}

/* --- HEADER --- */
.cart-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px;
  border-bottom: 1px solid #eee;
}
.header-tabs span { margin-right: 20px; font-weight: bold; cursor: pointer; }
.header-tabs .inactive { color: #999; font-weight: normal; }
.header-actions { display: flex; gap: 10px; } 

/* TESLİMAT BİLGİSİ */
.delivery-info {
  padding: 10px 20px;
  font-size: 0.9rem;
  border-bottom: 1px solid #eee;
}
.delivery-info a { color: #000; text-decoration: underline; margin-left: 5px; }

/* ÜRÜN LİSTESİ */
.cart-items-list { 
    padding: 0 20px;
    border-bottom: 1px solid #eee; 
}

/* KAMPANYA KODU */
.promo-code-section {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px;
  border-bottom: 1px solid #eee;
  cursor: pointer;
  font-weight: 500;
  font-size: 0.95rem;
  margin-top: 0; 
}
.promo-left { display: flex; align-items: center; gap: 10px; }

/* ÖNERİLER */
.recommendations-section { 
    padding: 30px 20px 20px 20px;
    border-bottom: 1px solid #eee; 
}
.recommendations-section h3 { 
    font-size: 1.1rem; 
    font-weight: 500;
    margin-bottom: 15px; 
}
.rec-grid { 
    display: flex; 
    gap: 10px; 
    overflow-x: auto; 
    padding-bottom: 10px; 
}
.rec-item { 
    flex: 0 0 auto; 
    width: 30%; 
    min-width: 120px;
}
.rec-item img { 
    width: 100%; 
    height: auto; 
    aspect-ratio: 2/3; 
    object-fit: cover; 
}

/* ÜCRETSİZ GÖNDERİM */
.delivery-benefit-section {
    background-color: #fff;
    padding: 15px 20px;
    border-bottom: 1px solid #eee;
}

.benefit-heading {
    font-weight: bold;
    font-size: 0.95rem;
    display: block;
    margin-bottom: 10px;
}

.benefit-content {
    display: flex;
    justify-content: space-between;
    align-items: center;
    font-size: 0.9rem;
}

.benefit-text {
    color: #000;
    font-weight: normal;
}

.benefit-info-btn {
    color: #666;
    text-decoration: underline;
    font-weight: bold;
    font-size: 0.85rem;
    cursor: pointer;
}

/* FOOTER ALANI */
.cart-footer-section { 
    padding: 20px;
    background-color: white;
}

/* Sepet Özeti Butonunu Siyah Yapmak İçin */
:deep(.checkout-btn) {
    border-radius: 0;
    letter-spacing: 0.5px;
    background-color: #000 !important;
    color: white !important;
}

/* ORTAK İKON STİLİ */
.icon-btn { background: none; border: none; cursor: pointer; padding: 0; color: #333; }

@media (max-width: 768px) {
  .cart-page { max-width: 100%; border: none; }
}
</style>