<template>
  <div class="thank-wrapper">
    <div class="thank-card">
      <div class="icon">🎉</div>
      <h2 class="title">Terima Kasih!</h2>

      <button class="btn-back" @click="backToContractForm">
        🔄 Kembali ke Form Kontrak
      </button>
    </div>
  </div>
</template>

<script setup>
const emit = defineEmits(["back"]);

function backToContractForm() {
  emit("back");
}
</script>

<style scoped>
.thank-wrapper {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 80vh;
  background: linear-gradient(135deg, #f0fdf4, #ffffff);
  padding: 1rem;
}

.thank-card {
  background: white;
  padding: 3rem 2.5rem;
  border-radius: 16px;
  box-shadow: 0 8px 24px rgba(0,0,0,0.1);
  text-align: center;
  max-width: 400px;
  animation: fadeIn 0.5s ease;
}

.icon {
  font-size: 3rem;
  margin-bottom: 1rem;
  animation: bounce 1s infinite;
}

.title {
  font-size: 1.8rem;
  font-weight: bold;
  color: #42b983;
  margin-bottom: 2rem;
}

.btn-back {
  background-color: #3498db;
  color: white;
  border: none;
  padding: 0.9rem 1.2rem;
  border-radius: 10px;
  font-size: 1rem;
  cursor: pointer;
  transition: all 0.25s ease;
}

.btn-back:hover {
  background-color: #2980b9;
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(20px);}
  to { opacity: 1; transform: translateY(0);}
}

@keyframes bounce {
  0%, 100% { transform: translateY(0);}
  50% { transform: translateY(-10px);}
}
</style>
