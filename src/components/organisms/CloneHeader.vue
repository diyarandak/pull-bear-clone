<script setup>
import HeaderSearch from '../molecules/HeaderSearch.vue';
import logoImg from '@/assets/logo1.jpg';
</script>

<template>
  <header class="header-container">
    
    <div class="header-left">
      <button class="icon-btn hamburger-btn">
        <svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.3" stroke-linecap="round" stroke-linejoin="round">
          <line x1="3" y1="12" x2="21" y2="12"></line>
          <line x1="3" y1="6" x2="21" y2="6"></line>
          <line x1="3" y1="18" x2="21" y2="18"></line>
        </svg>
      </button>
    </div>

    <div class="header-center">
      <a href="#" class="logo-link">
        <img :src="logoImg" alt="PULL&BEAR" class="brand-logo-img" />
      </a>
    </div>

    <div class="header-right">
      <HeaderSearch />

      <button class="icon-btn profile-btn">
        <svg width="26" height="26" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.3">
           <circle cx="12" cy="6.5" r="3.5"></circle>
           <rect x="4" y="14" width="16" height="7"></rect> 
        </svg>
      </button>

      <button class="icon-btn cart-btn">
        <svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.3">
          <path d="M8 8 A4 4 0 0 1 16 8"></path>
          <rect x="4" y="8" width="16" height="12"></rect>
        </svg>
      </button>
    </div>

  </header>
</template>

<style scoped>
.header-container {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 22px 40px; 
  background-color: white;
  font-family: 'Helvetica Neue', Helvetica, Arial, sans-serif;
  width: 100%;
  box-sizing: border-box;
}

.logo-link {
  display: block;
  cursor: pointer;
}

.brand-logo-img {
  display: block;
  height: 33px; 
  width: auto;
  transition: opacity 0.2s;
}

.logo-link:hover .brand-logo-img {
  opacity: 0.8;
}

.header-right {
  display: flex;
  align-items: center;
  gap: 20px;
}

.icon-btn {
  background: none;
  border: none;
  cursor: pointer;
  padding: 0;
  display: flex;
  align-items: center;
  color: #000;
}

.icon-btn:hover {
  opacity: 0.6;
}

@media (max-width: 768px) {
  .header-container {
    padding: 15px 20px;
  }
  .brand-logo-img {
    height: 24px;
  }
  .header-right {
    gap: 15px;
  }
}
</style>