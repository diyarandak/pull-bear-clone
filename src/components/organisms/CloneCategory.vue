<script setup>
import { ref, computed } from 'vue';
import CategoryLink from '../atoms/CategoryLink.vue';

// Aktif Cinsiyet (Varsayılan: Kadın)
const activeGender = ref('woman');

// --- VERİLER (Görseldekiyle Birebir Aynı) ---

const womanData = {
  topSection: [
    { text: 'Yeni Ürünler', isBold: true },
    { text: 'Parfüm', isBold: true },
    { text: 'Parti', isBold: true }
  ],
  collection: [
    { text: 'Kampanyalar', isBlue: true },
    { text: 'Mont ve ceket' },      // Düzeltildi
    { text: 'Mont | Trençkot' },    // Düzeltildi
    { text: 'Jean' },
    { text: 'Pantolonlar' },
    { text: 'Kazak | Hirka' },
    { text: 'Gömlek | Bluz' },
    { text: 'Sweatshirtler' },
    { text: 'Elbise' },
    { text: 'Tişört' },
    { text: 'Top | Body' },
    { text: 'Blazer | Takim elbise' },
    { text: 'Eşofman' },
    { text: 'Etek | Şort' },
    { text: 'Ayakkabı' },
    { text: 'Çantalar' },
    { text: 'Aksesuarlar' },
    { text: 'Hediye Kartı' }
  ],
  inspiration: [
    { text: 'The Fitting Room' },
    { text: 'Total look' },
    { text: 'Lisanslı' },
    { text: '%10’a varan indirimli paketini oluştur' },
    { text: 'PB Community' },
    { text: 'Pacific Republic' },
    { text: 'Often' }
  ]
};

const manData = {
  topSection: [
    { text: 'Yeni Ürünler', isBold: true }, // Erkek tarafı için varsayılan
    { text: 'Parfüm', isBold: true }
  ],
  collection: [
    { text: 'Kampanyalar', isBlue: true },
    { text: 'Ceket | Mont' },
    { text: 'Sweatshirtler' },
    { text: 'Tişört' },
    { text: 'Pantolonlar' },
    { text: 'Jean' },
    { text: 'Kazak | Hirka' },
    { text: 'Gömlekler' },
    { text: 'Pololar' },
    { text: 'Şort' },
    { text: 'Eşofman' },
    { text: 'Basic' },
    { text: 'Ayakkabı' },
    { text: 'Çanta | Sırt çantası' },
    { text: 'Aksesuarlar' },
    { text: 'Hediye Kartı' }
  ],
  inspiration: [
    { text: 'Bestsellers' },
    { text: 'Lisanslı' },
    { text: 'Total look' },
    { text: 'The Fitting Room' },
    { text: '%10’a varan indirimli paketini oluştur' },
    { text: 'PB Community' },
    { text: 'Often' }
  ]
};

const currentData = computed(() => {
  return activeGender.value === 'woman' ? womanData : manData;
});

</script>

<template>
  <div class="category-menu-container">
    
    <div class="menu-header">
      <button class="close-btn">
        <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.2"><line x1="18" y1="6" x2="6" y2="18"></line><line x1="6" y1="6" x2="18" y2="18"></line></svg>
      </button>
      
      <div class="gender-tabs">
        <button 
          class="tab-btn" 
          :class="{ active: activeGender === 'woman' }" 
          @click="activeGender = 'woman'"
        >
          Kadın
        </button>
        <button 
          class="tab-btn" 
          :class="{ active: activeGender === 'man' }" 
          @click="activeGender = 'man'"
        >
          Erkek
        </button>
      </div>
    </div>

    <div class="menu-content">
      
      <div class="top-links">
        <ul class="link-list">
          <CategoryLink 
            v-for="(item, i) in currentData.topSection" 
            :key="i" 
            :text="item.text" 
            :isBold="item.isBold" 
          />
        </ul>
      </div>

      <div class="columns-wrapper">
        
        <div class="col">
          <h3 class="section-title">Koleksiyon</h3>
          <ul class="link-list">
            <CategoryLink 
              v-for="(item, i) in currentData.collection" 
              :key="i" 
              :text="item.text" 
              :isBlue="item.isBlue" 
            />
          </ul>
        </div>

        <div class="col">
          <h3 class="section-title">İlham Al</h3>
          <ul class="link-list">
            <CategoryLink 
              v-for="(item, i) in currentData.inspiration" 
              :key="i" 
              :text="item.text" 
            />
          </ul>
        </div>

      </div>

    </div>
  </div>
</template>

<style scoped>
.category-menu-container {
  background-color: white;
  min-height: 100vh;
  font-family: 'Helvetica Neue', Helvetica, Arial, sans-serif;
  /* MARJİN DÜZELTMESİ: */
  /* Üstten 40px, yanlardan %15 (daha az boşluk, daha sola yakın) */
  padding: 40px 15%; 
  width: 100%;
  box-sizing: border-box;
}

/* HEADER STİLLERİ */
.menu-header {
  display: flex;
  align-items: center;
  margin-bottom: 50px;
  gap: 60px; /* X ile Menü arası mesafe */
}

.close-btn {
  background: none;
  border: none;
  cursor: pointer;
  padding: 0;
  color: #000;
}

.gender-tabs {
  display: flex;
  gap: 30px;
}

.tab-btn {
  background: none;
  border: none;
  font-size: 1rem;
  font-weight: 700; /* Kalın font */
  cursor: pointer;
  color: #999; 
  padding: 0;
  transition: color 0.3s;
}

.tab-btn.active {
  color: #000; 
}

/* LİSTE STİLLERİ */
.link-list {
  padding: 0;
  margin: 0;
}

.top-links {
  margin-bottom: 50px;
}

/* KOLON YAPISI */
.columns-wrapper {
  display: flex;
  /* İki sütun arasındaki mesafeyi açtık (Görseldeki gibi) */
  gap: 200px; 
}

.col {
  /* Sütunlar kendi içeriği kadar yer kaplasın */
  flex-shrink: 0; 
}

.section-title {
  font-size: 0.9rem;
  font-weight: 800;
  margin-bottom: 25px;
  color: #000;
}

/* MOBİL UYUM */
@media (max-width: 1024px) {
  .category-menu-container {
    padding: 20px 5%; /* Tablette yanları daralt */
  }
  .columns-wrapper {
    gap: 50px; /* Aralığı daralt */
  }
}

@media (max-width: 768px) {
  .columns-wrapper {
    flex-direction: column;
    gap: 40px;
  }
  .menu-header {
    gap: 30px;
  }
}
</style>