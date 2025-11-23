<script setup>
defineProps(['total']);
</script>

<template>
  <div class="cart-summary">
    <div class="summary-row total">
      <div class="label">
        <span>Toplam</span>
        <small>KDV dahil</small>
      </div>
      <div class="value">{{ total }} TL</div>
    </div>

    <button class="checkout-btn">Siparişi işle</button>
  </div>
</template>

<style scoped>
.cart-summary {
  padding-top: 20px;
  border-top: 1px solid #eee;
  font-family: 'Helvetica Neue', Helvetica, Arial, sans-serif;
}

.summary-row.total {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 25px;
  font-size: 1.1rem;
  font-weight: bold;
}

.label small {
  font-weight: normal;
  color: #666;
  font-size: 0.8rem;
  margin-left: 8px;
}

.checkout-btn {
  width: 100%;
  padding: 18px;
  background-color: #000;
  color: white;
  border: none;
  font-size: 1rem;
  font-weight: bold;
  text-transform: uppercase;
  cursor: pointer;
  transition: background-color 0.2s;
}

.checkout-btn:hover {
  background-color: #333;
}
</style>