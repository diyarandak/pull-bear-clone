<script setup>
import FooterHeading from '../atoms/FooterHeading.vue';
import FooterLink from '../atoms/FooterLink.vue';

const helpLinks = ['Sıkça sorulan sorular', 'İade talebinin işlenmesi', 'Hediye kartı', 'Mağaza fişi'];
const companyLinks = ['Biz kimiz?', 'Bizimle çalış', 'Cayma hakkı', 'Resmi Bilgiler'];
const socialLinks = ['Tiktok', 'Instagram', 'Facebook', 'X', 'Youtube', 'Spotify', 'Pinterest'];
const legalLinks = ['Çerez tercihleri', 'Gizlilik politikası', 'Satın alma koşulları', 'Çerez politikası', 'T&C Pull&Bear Community'];
</script>

<template>
  <footer class="footer-container">
    <div class="footer-content">
      
      <div class="footer-columns">
        
        <div class="column">
          <FooterHeading text="Yardım" />
          <ul>
            <FooterLink v-for="link in helpLinks" :key="link" :text="link" />
          </ul>
        </div>

        <div class="column">
          <FooterHeading text="Şirket" />
          <ul>
            <FooterLink v-for="link in companyLinks" :key="link" :text="link" />
          </ul>
        </div>

        <div class="column">
          <FooterHeading text="Sosyal Medya" />
          <ul>
            <FooterLink v-for="link in socialLinks" :key="link" :text="link" />
          </ul>
        </div>

      </div>

      <div class="footer-bottom">
        
        <div class="legal-links">
          <template v-for="(link, index) in legalLinks" :key="index">
            <a href="#" class="legal-link">{{ link }}</a>
            <span v-if="index < legalLinks.length - 1" class="separator">|</span>
          </template>
        </div>

        <div class="region-selector">
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
            <circle cx="12" cy="12" r="10"></circle>
            <line x1="2" y1="12" x2="22" y2="12"></line>
            <path d="M12 2a15.3 15.3 0 0 1 4 10 15.3 15.3 0 0 1-4 10 15.3 15.3 0 0 1-4-10 15.3 15.3 0 0 1 4-10z"></path>
          </svg>
          <span class="region-text">Turkey / Türkiye</span>
          <span class="sep">|</span>
          <span class="lang-text">Türkçe</span>
        </div>

      </div>

    </div>
  </footer>
</template>

<style scoped>
.footer-container {
  width: 100%;
  background-color: #ffffff;
  border-top: 1px solid #e5e5e5;
  font-family: 'Helvetica Neue', Helvetica, Arial, sans-serif;
  display: flex;
  justify-content: center;
  padding-top: 80px;
  padding-bottom: 40px;
}

.footer-content {
  width: 100%;
  max-width: 1400px;
  padding: 0 60px;
  display: flex;
  flex-direction: column;
}

/* --- SÜTUN DÜZENİ --- */
.footer-columns {
  display: flex;
  justify-content: center;
  /* İki başlık arasındaki mesafeyi ayarlar */
  gap: 50px; 
  margin-bottom: 100px;
}

.column {
  min-width: 160px; 
}

.column ul {
  padding: 0;
  margin: 0;
}

/* Satır Arası Boşluklar */
:deep(.footer-link-item) {
  margin-bottom: 15px !important;
}

:deep(.footer-heading) {
  margin-bottom: 25px !important;
}

/* --- ALT KISIM --- */
.footer-bottom {
  border-top: 1px solid #e5e5e5;
  padding-top: 30px;
  display: flex;
  justify-content: center;
  align-items: center;
  flex-wrap: wrap;
  gap: 30px;
}

.legal-links {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  align-items: center;
  gap: 0; 
}

.legal-link {
  text-decoration: none;
  color: #666;
  font-size: 0.88rem;
  white-space: nowrap;
  transition: color 0.2s;
}

.legal-link:hover {
  color: #000;
}

/* Araya giren çizgi stili */
.separator {
  color: #ccc;
  margin: 0 12px;
  font-weight: 300;
  font-size: 0.8rem;
}

.region-selector {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 0.935rem;
  font-weight: 400;
  color: #666;
  white-space: nowrap;
}

.sep {
  color: #999;
  font-weight: 400;
  margin: 0 5px;
}

/* MOBİL UYUM */
@media (max-width: 1024px) {
  .footer-columns {
    gap: 40px;
  }
  .footer-content {
    padding: 0 40px;
  }
}

@media (max-width: 768px) {
  .footer-container { 
    padding: 50px 0 30px; 
  }
  
  .footer-content { 
    padding: 0 20px; 
  }
  
  .footer-columns {
    flex-direction: column;
    align-items: flex-start;
    gap: 50px;
    margin-bottom: 60px;
  }
  
  .footer-bottom {
    flex-direction: column;
    align-items: flex-start;
    gap: 25px;
  }
  
  .legal-links {
    flex-direction: column;
    gap: 15px;
    align-items: flex-start;
  }
}
</style>