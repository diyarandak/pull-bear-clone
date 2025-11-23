<script setup>
import { ref } from 'vue';

// --- ORGANİZMALAR ---
import CloneHeader from './components/organisms/CloneHeader.vue';
import CloneFooter from './components/organisms/CloneFooter.vue';
import CloneLogin from './components/organisms/CloneLogin.vue';
import CloneProductDetail from './components/organisms/CloneProductDetail.vue';
import CloneCart from './components/organisms/CloneCart.vue';
import CloneCategory from './components/organisms/CloneCategory.vue';
import CloneSlider from './components/organisms/CloneSlider.vue';
import CloneProfile from './components/organisms/CloneProfile.vue';
import CloneNewArrivals from './components/organisms/CloneNewArrivals.vue';
import CloneFavorites from './components/organisms/CloneFavorites.vue';

const activeTab = ref('Header');

const tabs = [
  { name: '1. Header', key: 'Header' },
  { name: '2. Footer', key: 'Footer' },
  { name: '3. Üyelik Girişi', key: 'Login' },
  { name: '4. Ürün Detay', key: 'Product' },
  { name: '5. Sepetim', key: 'Cart' },
  { name: '6. Kategoriler', key: 'Category' },
  { name: '7. Banner Slider', key: 'Slider' },
  { name: '8. Profil', key: 'Profile' },
  { name: '9. Ürün Listesi', key: 'NewArrivals' },
  { name: '10. Favorilerim', key: 'Favorites' },
];
</script>

<template>
  <div class="main-layout">
    
    <aside class="sidebar">
      <div class="sidebar-header">
        <h1 class="brand-title">PULL&BEAR <span class="subtitle">CLONE</span></h1>
      </div>
      
      <ul class="nav-list">
        <li 
          v-for="tab in tabs" 
          :key="tab.key"
          :class="{ active: activeTab === tab.key }"
          @click="activeTab = tab.key"
        >
          {{ tab.name }}
        </li>
      </ul>
    </aside>

    <main class="content-area">
      
      <div v-if="activeTab === 'Header'">
        <div class="preview-bar">Header Organizması</div>
        <div class="component-box no-padding" style="min-height: auto;">
            <CloneHeader />
        </div>
      </div>

      <div v-else-if="activeTab === 'Footer'">
        <div class="preview-bar">Footer Organizması</div>
        <div class="component-box no-padding" style="min-height: auto;">
            <CloneFooter />
        </div>
      </div>

      <div v-else-if="activeTab === 'Login'">
        <div class="preview-bar">Login Organizması</div>
        <div class="component-box centered bg-gray"><CloneLogin /></div>
      </div>

      <div v-else-if="activeTab === 'Product'">
        <div class="preview-bar">Ürün Detay Organizması</div>
        <div class="component-box no-padding"><CloneProductDetail /></div>
      </div>

      <div v-else-if="activeTab === 'Cart'">
        <div class="preview-bar">Sepet Organizması</div>
        <div class="component-box centered"><CloneCart /></div>
      </div>

      <div v-else-if="activeTab === 'Category'">
        <div class="preview-bar">Kategori Organizması</div>
        <div class="component-box scrollable"><CloneCategory /></div>
      </div>

      <div v-else-if="activeTab === 'Slider'">
        <div class="preview-bar">Slider Organizması</div>
        <div class="component-box overflow-hidden"><CloneSlider /></div>
      </div>

      <div v-else-if="activeTab === 'Profile'">
        <div class="preview-bar">Profil Organizması</div>
        <div class="component-box centered bg-gray">
          <CloneProfile user-name="Diyar Andak" user-email="diyarandak16@gmail.com" />
        </div>
      </div>

      <div v-else-if="activeTab === 'NewArrivals'">
        <div class="preview-bar">Ürün Listeleme Organizması</div>
        <div class="component-box overflow-hidden"><CloneNewArrivals /></div>
      </div>

      <div v-else-if="activeTab === 'Favorites'">
        <div class="preview-bar">Favoriler Organizması</div>
        <div class="component-box centered"><CloneFavorites /></div>
      </div>

    </main>
  </div>
</template>

<style>
/* GENEL RESET */
body { 
  margin: 0; 
  font-family: 'Helvetica Neue', Helvetica, Arial, sans-serif; 
  background-color: #fff; 
  color: #000;
}

.main-layout { 
  display: flex; 
  height: 100vh; 
  overflow: hidden;
}

/* SIDEBAR TASARIMI */
.sidebar {
  width: 280px;
  background-color: #fff;
  border-right: 1px solid #e5e5e5;
  display: flex;
  flex-direction: column;
  flex-shrink: 0;
  height: 100%;
  overflow-y: auto;
}

.sidebar-header {
  padding: 40px 30px;
  border-bottom: 1px solid #f5f5f5;
}

.brand-title {
  font-size: 1.1rem;
  font-weight: 900;
  letter-spacing: 1px;
  margin: 0;
  color: #000;
  text-transform: uppercase;
}

.subtitle {
  font-weight: 300;
  color: #666;
}

.nav-list { 
  list-style: none; 
  padding: 20px 0; 
  margin: 0; 
}

.sidebar li {
  padding: 18px 30px;
  cursor: pointer;
  font-size: 0.9rem;
  color: #666;
  font-weight: 400;
  transition: all 0.3s ease;
  border-left: 4px solid transparent;
}

.sidebar li:hover { 
  background-color: #f9f9f9; 
  color: #000; 
  padding-left: 35px;
}

.sidebar li.active { 
  color: #000; 
  font-weight: 700;
  background-color: #f4f4f4; 
  border-left-color: #000;
}

/* İÇERİK ALANI */
.content-area {
  flex-grow: 1;
  background-color: #fafafa;
  padding: 40px;
  overflow-y: auto;
  height: 100%;
  position: relative;
}

.preview-bar {
  font-size: 0.8rem;
  color: #999;
  text-transform: uppercase;
  letter-spacing: 1px;
  margin-bottom: 15px;
  font-weight: 600;
}

/* BİLEŞEN KUTUSU */
.component-box {
  background-color: white;
  border: 1px solid #e5e5e5;
  box-shadow: 0 4px 20px rgba(0,0,0,0.03);
  min-height: 300px; /* Varsayılan yükseklik */
  padding: 20px;
}

/* Yardımcı Sınıflar */
.centered {
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 60px;
}

.bg-gray {
  background-color: #f4f4f4;
}

.no-padding {
  padding: 0 !important;
}

.scrollable {
  padding: 0;
  overflow-y: auto;
  max-height: 90vh;
}

.overflow-hidden {
  padding: 0;
  overflow: hidden;
}
</style>