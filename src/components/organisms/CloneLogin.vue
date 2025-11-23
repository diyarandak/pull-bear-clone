<script setup>
import BaseInput from '../atoms/BaseInput.vue';
import BaseButton from '../atoms/BaseButton.vue';

const closeLogin = () => {
  console.log("Kapatılıyor...");
};
</script>

<template>
  <div class="login-wrapper">
    
    <div class="login-header">
      <h2 class="modal-title">Oturum aç / Kayıt Ol</h2>
      <button class="close-btn" @click="closeLogin">
        <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1">
          <line x1="18" y1="6" x2="6" y2="18"></line>
          <line x1="6" y1="6" x2="18" y2="18"></line>
        </svg>
      </button>
    </div>

    <div class="login-content">
      
      <h3 class="input-label-title">Telefon numaranı veya e-posta adresini gir</h3>
      
      <div class="input-group">
        <BaseInput placeholder="Telefon / E-posta" class="sharp-input" />
      </div>

      <div class="checkbox-group">
        <input type="checkbox" id="keep-signed-in" />
        <label for="keep-signed-in">Oturumu açık tut</label>
      </div>

      <BaseButton text="Sonraki" class="sharp-black-btn" />

      <div class="links-container">
        <a href="#" class="text-link">Kodla erişim</a>
        <a href="#" class="text-link">Şifrenizi mi unuttunuz?</a>
      </div>

      <div class="info-box">
        Kaydolmadan verdiğiniz siparişleri ve yaptığınız iadeleri buradan sorgulayın.
      </div>

      <p class="footer-note">
        Girdiğin telefon numarasını/e-posta adresini doğrulama kodunu göndermek için kullanacağız.
      </p>

    </div>
  </div>
</template>

<style scoped>
/* --- GENEL KUTU (DİKDÖRTGEN FORM) --- */
.login-wrapper {
  background-color: white; /* Beyaz zemin geri geldi */
  border: 1px solid #e5e5e5; /* İnce çerçeve ekledik ki dikdörtgen belli olsun */
  max-width: 520px; /* Genişlik sınırı */
  margin: 40px auto; /* Üstten boşluk bırakıp ortaladık */
  font-family: 'Helvetica Neue', Helvetica, Arial, sans-serif;
  box-shadow: 0 4px 20px rgba(0,0,0,0.05); /* Hafif gölge ile öne çıkardık */
}

/* --- HEADER --- */
.login-header {
  display: flex;
  justify-content: center;
  align-items: center;
  position: relative;
  padding: 20px 0;
  margin-bottom: 10px;
  border-bottom: 1px solid #e5e5e5; 
}

.modal-title {
  font-size: 1rem;
  font-weight: 700;
  color: #000;
  margin: 0;
}

.close-btn {
  position: absolute;
  right: 20px; /* Kenardan biraz içeride */
  background: none;
  border: none;
  cursor: pointer;
  padding: 0;
  color: #000;
}

/* --- İÇERİK --- */
.login-content {
  padding: 20px 30px 40px 30px; /* Alttan padding vererek dikdörtgeni uzattık */
}

.input-label-title {
  font-size: 1.1rem;
  font-weight: 700;
  margin-bottom: 25px;
  color: #000;
}

.input-group {
  margin-bottom: 20px;
}

/* INPUT (Keskin Köşe) */
:deep(.base-input) {
  padding: 16px;
  font-size: 1rem;
  border: 1px solid #000;
  border-radius: 0 !important;
  width: 100%;
}

/* CHECKBOX */
.checkbox-group {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 30px;
}

.checkbox-group input {
  width: 22px;
  height: 22px;
  border: 1px solid #ccc;
  cursor: pointer;
  accent-color: #000;
}

.checkbox-group label {
  font-size: 1rem;
  cursor: pointer;
}

/* BUTON (Siyah, Keskin) */
:deep(.sharp-black-btn) {
  width: 100%;
  background-color: #000;
  color: white;
  border-radius: 0 !important;
  padding: 18px;
  font-size: 1rem;
  font-weight: 500;
  text-transform: none;
  margin-bottom: 30px;
  border: none;
  cursor: pointer;
}

:deep(.sharp-black-btn:hover) {
  opacity: 0.9;
}

/* LİNKLER */
.links-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 20px;
  margin-bottom: 40px;
}

.text-link {
  color: #000;
  text-decoration: underline;
  font-size: 1rem;
}

/* GRİ KUTU */
.info-box {
  background-color: #f5f5f5;
  padding: 20px;
  font-size: 0.95rem;
  line-height: 1.5;
  margin-bottom: 40px;
  color: #000;
}

/* ALT NOT */
.footer-note {
  font-size: 0.85rem;
  text-align: center;
  color: #000;
  line-height: 1.4;
  max-width: 90%;
  margin: 0 auto;
}
</style>