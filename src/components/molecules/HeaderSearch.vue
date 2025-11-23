<script setup>
</script>

<template>
  <div class="search-wrapper">
    <input type="text" placeholder="Ara" class="search-input" />
  </div>
</template>

<style scoped>
.search-wrapper {
  /* İkonlarla arasına mesafe zaten Header'daki gap ile sağlanıyor */
}

.search-input {
  border: none;
  border-bottom: 1px solid #000;
  padding: 8px 0; /* Padding biraz artırıldı */
  font-size: 1rem; /* Font boyutu biraz artırıldı */
  /* DÜZELTME: Genişlik 150px'ten 200px'e çıkarıldı */
  width: 200px; 
  outline: none;
  font-family: 'Helvetica Neue', Helvetica, Arial, sans-serif;
  background: transparent;
  transition: border-color 0.3s;
}

.search-input::placeholder {
  color: #000;
  opacity: 1; /* Firefox için */
}

.search-input:focus {
  border-bottom-color: #666; /* Odaklanınca hafif grileşsin */
}

/* Mobilde gizle */
@media (max-width: 768px) {
  .search-wrapper {
    display: none;
  }
}
</style>