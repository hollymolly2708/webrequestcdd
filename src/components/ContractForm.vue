<template>
  <div class="form-wrapper">
    <div class="card">
      <div class="icon">📄</div>
      <h2 class="title">Masukkan Nomor Kontrak</h2>
      <p class="subtitle">Silakan masukkan nomor kontrak Anda untuk melanjutkan</p>

      <input
        v-model="localData.contractNumber"
        type="text"
        placeholder="Cth: 1234567890123"
        class="input"
      />

      <button
        @click="validateContract"
        class="btn"
        :disabled="loading || !localData.contractNumber"
      >
        <span v-if="!loading">Selanjutnya</span>
        <span v-else class="loader"></span>
      </button>
    </div>

    <!-- 💬 Custom Alert Modal -->
    <transition name="fade">
      <div v-if="showAlert" class="alert-overlay" @click="closeAlert">
        <div class="alert-box" @click.stop>
          <div class="alert-icon" :class="alertType">
            <span v-if="alertType === 'success'">✅</span>
            <span v-else-if="alertType === 'error'">❌</span>
            <span v-else>ℹ️</span>
          </div>
          <p class="alert-message">{{ alertMessage }}</p>
          <button class="alert-btn" @click="closeAlert">Tutup</button>
        </div>
      </div>
    </transition>
  </div>
</template>

<script setup>
import { reactive, ref } from "vue";
import axios from "axios";

const props = defineProps(["formData"]);
const emit = defineEmits(["next", "error"]);

const localData = reactive(props.formData);
const loading = ref(false);

// === Custom Alert ===
const showAlert = ref(false);
const alertMessage = ref("");
const alertType = ref("info");
let autoNextTimer = null;

function showCustomAlert(message, type = "info", autoNext = false) {
  alertMessage.value = message;
  alertType.value = type;
  showAlert.value = true;

  // Jika alert gagal, beri jeda 2 detik sebelum tertutup otomatis
  if (!autoNext) {
    autoNextTimer = setTimeout(() => {
      closeAlert();
    }, 2000);
  }
}

function closeAlert() {
  showAlert.value = false;
  if (autoNextTimer) {
    clearTimeout(autoNextTimer);
    autoNextTimer = null;
  }
}

async function validateContract() {
  if (!localData.contractNumber) return;
  loading.value = true;
  try {
    const response = await axios.get("http://localhost:8080/validate", {
      params: { contractNumber: localData.contractNumber },
    });

    if (response.data.data === true) {
      showCustomAlert("Nomor kontrak valid ✅", "success", true);
      emit("next");
    } else {
      showCustomAlert("Nomor kontrak tidak valid ❌", "error");
    }
  } catch (error) {
    console.error(error);
    showCustomAlert("Terjadi kesalahan saat validasi.", "error");
    emit("error", "Terjadi kesalahan saat validasi");
  } finally {
    loading.value = false;
  }
}
</script>

<style scoped>
/* === Layout Wrapper === */
.form-wrapper {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
  background-color: #f9f9f9;
}

/* === Card === */
.card {
  background: white;
  padding: 4rem 3rem;
  border-radius: 28px;
  box-shadow: 0 14px 40px rgba(0, 0, 0, 0.1);
  width: 100%;
  max-width: 480px;
  text-align: center;
  transition: all 0.3s ease;
}

.icon {
  font-size: 3rem;
  margin-bottom: 1.2rem;
}

.title {
  margin-bottom: 1rem;
  font-size: 1.8rem;
  color: #222;
}

.subtitle {
  margin-bottom: 2rem;
  font-size: 1rem;
  color: #666;
}

/* === Input Field === */
.input {
  width: 100%;
  padding: 1rem 1.2rem;
  border: 1.5px solid #ccc;
  border-radius: 14px;
  font-size: 1.1rem;
  font-weight: 500;
  outline: none;
  transition: border-color 0.3s ease, box-shadow 0.3s ease;
  color: #333;
  box-sizing: border-box;
}

.input::placeholder {
  color: #aaa;
  font-weight: 400;
}

.input:focus {
  border-color: #42b983;
  box-shadow: 0 0 8px rgba(66, 185, 131, 0.35);
}

/* === Button === */
.btn {
  width: 100%;
  margin-top: 2rem;
  background-color: #42b983;
  color: white;
  border: none;
  padding: 1.1rem;
  border-radius: 14px;
  font-size: 1.15rem;
  font-weight: 600;
  cursor: pointer;
  transition: background-color 0.3s ease, transform 0.2s ease;
  box-shadow: 0 6px 16px rgba(66, 185, 131, 0.4);
  user-select: none;
}

.btn:hover:not(:disabled) {
  background-color: #369c6f;
  transform: translateY(-3px);
}

.btn:disabled {
  background-color: #a6d8be;
  cursor: not-allowed;
}

/* === Loader === */
.loader {
  display: inline-block;
  width: 22px;
  height: 22px;
  border: 3px solid #ffffff70;
  border-top: 3px solid white;
  border-radius: 50%;
  animation: spin 0.8s linear infinite;
}

@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}

/* === Custom Alert === */
.alert-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.45);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 99;
  backdrop-filter: blur(3px);
}

.alert-box {
  background: #fff;
  padding: 2rem 2.5rem;
  border-radius: 16px;
  text-align: center;
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.15);
  animation: popIn 0.35s ease;
  width: 320px;
}

.alert-icon {
  font-size: 2.5rem;
  margin-bottom: 1rem;
}

.alert-message {
  font-size: 1rem;
  color: #2d3436;
  margin-bottom: 1.5rem;
  white-space: pre-line;
}

.alert-btn {
  background: #42b983;
  color: white;
  border: none;
  border-radius: 8px;
  padding: 0.6rem 1.2rem;
  cursor: pointer;
  transition: all 0.25s ease;
}

.alert-btn:hover {
  background: #37a774;
}

.alert-icon.success span {
  color: #2ecc71;
}
.alert-icon.error span {
  color: #e74c3c;
}
.alert-icon.info span {
  color: #3498db;
}

/* === Animation === */
@keyframes popIn {
  from {
    transform: scale(0.8);
    opacity: 0;
  }
  to {
    transform: scale(1);
    opacity: 1;
  }
}

.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.35s ease, transform 0.35s ease;
}
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
  transform: translateY(-10px);
}
</style>
