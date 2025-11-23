<script setup>
import ProfileMenuItem from '../molecules/ProfileMenuItem.vue';

defineProps({
  userName: String,
  userEmail: String
});
</script>

<template>
  <div class="profile-page">
    
    <div class="profile-header">
      <div class="user-info">
        <h2 class="name">{{ userName }}</h2>
        <span class="email">{{ userEmail }}</span>
      </div>
      <button class="close-btn">
        <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.2"><line x1="18" y1="6" x2="6" y2="18"></line><line x1="6" y1="6" x2="18" y2="18"></line></svg>
      </button>
    </div>

    <div class="menu-list">
      <ProfileMenuItem text="Siparişlerin" />
      <ProfileMenuItem text="İadelerin" />
      <ProfileMenuItem text="Kişisel bilgiler" />
      <ProfileMenuItem text="Adreslerin" />
      <ProfileMenuItem text="Wallet" />
      <ProfileMenuItem text="Bülten" />
      <ProfileMenuItem text="Müşteri Hizmetleri" />
    </div>

    <div class="logout-section">
      <button class="logout-btn">Oturumu kapat</button>
    </div>

  </div>
</template>

<style scoped>
.profile-page {
  background-color: white;
  font-family: 'Helvetica Neue', Helvetica, Arial, sans-serif;
  
  /* İSTEĞİN ÜZERİNE: Güncellenen Boyutlar */
  width: 496px; 
  min-height: 560px; 
  
  margin: 0 auto; 
  padding-top: 10px;
  
  /* İçerik taşmasın diye kutu modeli */
  box-sizing: border-box;
  
  /* Kart görünümü için gölge */
  box-shadow: 0 4px 25px rgba(0,0,0,0.1); 
  
  /* Taşan içerikleri (varsa) gizle */
  overflow: hidden; 
}

/* HEADER */
.profile-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  padding: 20px 25px; /* Kenar boşluklarını biraz artırdık */
  border-bottom: 1px solid #eee;
}

.name {
  font-size: 1.1rem;
  font-weight: 700;
  margin: 0 0 5px 0;
  color: #000;
}

.email {
  font-size: 0.9rem;
  color: #666;
}

.close-btn {
  background: none;
  border: none;
  cursor: pointer;
  padding: 0;
}

/* MENÜ */
.menu-list {
  width: 100%;
  padding: 0 25px; /* Kenar boşlukları artırıldı */
  box-sizing: border-box; 
}

/* BUTON ALANI */
.logout-section {
  padding: 30px 25px;
}

.logout-btn {
  width: 100%;
  background-color: #000;
  color: white;
  padding: 18px;
  font-size: 0.95rem;
  font-weight: 700;
  border: none;
  cursor: pointer;
  border-radius: 0; 
}

.logout-btn:hover {
  opacity: 0.9;
}
</style>