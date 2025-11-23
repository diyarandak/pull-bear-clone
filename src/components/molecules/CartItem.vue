<script setup>
defineProps(['image', 'title', 'price', 'quantity', 'size', 'color']);
</script>

<template>
  <div class="cart-item">
    
    <div class="item-image-col">
      <img :src="image" :alt="title" class="product-img" /> 
    </div>

    <div class="item-info-wrapper">
      <div class="item-info-col">
        <h3 class="item-title">{{ title }}</h3>
        <div class="item-price">{{ price }} TL</div>
        <div class="item-meta">
          <span>{{ quantity }} adet</span>
          <span class="separator">|</span>
          <span>{{ size }}</span>
          <span class="separator">|</span>
          <span>{{ color }}</span>
        </div>
      </div>

      <div class="item-actions-row">
        <button class="icon-btn">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><path d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78z"></path></svg>
        </button>
        <button class="icon-btn">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><path d="M17 3a2.828 2.828 0 1 1 4 4L7.5 20.5 2 22l1.5-5.5L17 3z"></path></svg>
        </button>
        <button class="icon-btn delete-btn">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><polyline points="3 6 5 6 21 6"></polyline><path d="M19 6v14a2 2 0 0 1-2 2H7a2 2 0 0 1-2-2V6m3 0V4a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2v2"></path><line x1="10" y1="11" x2="10" y2="17"></line><line x1="14" y1="11" x2="14" y2="17"></line></svg>
        </button>
      </div>
    </div>
  </div>
</template>

<style scoped>
.cart-item {
  display: flex;
  padding: 20px 0;
  font-family: 'Helvetica Neue', Helvetica, Arial, sans-serif;
  border-bottom: 1px solid #eee; 
}

.item-image-col {
  width: 100px;
  margin-right: 15px; 
  flex-shrink: 0;
}

.product-img {
  width: 100%;
  height: auto;
  aspect-ratio: 2/3;
  object-fit: cover;
}

.item-info-wrapper {
  flex-grow: 1;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
}

.item-title {
  font-size: 1rem;
  font-weight: 500;
  margin: 0 0 5px 0;
  color: #000;
}

.item-price {
  font-size: 0.95rem; 
  font-weight: normal;
  margin-bottom: 10px;
}

.item-meta {
  font-size: 0.95rem; 
  color: #000; 
  display: flex;
  align-items: center;
}

.separator {
  margin: 0 8px;
  color: #000;
}

.item-actions-row {
  display: flex;
  justify-content: flex-end; 
  gap: 20px;
  margin-top: 15px;
}

.icon-btn {
  background: none;
  border: none;
  cursor: pointer;
  padding: 0;
  color: #333;
}
</style>