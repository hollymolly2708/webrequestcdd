<template>
  <div class="form-wrapper">
    <div class="card">
      <h2 class="title">Verifikasi OTP</h2>
      <p class="subtitle">
        Silakan minta OTP terlebih dahulu untuk melanjutkan proses verifikasi
      </p>

      <div class="otp-section">
        <!-- 🔘 Tombol utama request OTP -->
        <button class="btn-request" @click="requestOtp" :disabled="otpRequested">
          {{ otpRequested ? "OTP Telah Dikirim" : "Kirim OTP" }}
        </button>

        <!-- 🧩 Muncul setelah OTP diminta -->
        <transition name="fade">
          <div v-if="otpRequested" class="otp-input-section">
            <label for="otp" class="otp-label">Masukkan Kode OTP</label>
            <input
              id="otp"
              v-model="otpInput"
              placeholder="••••••"
              class="otp-input"
              maxlength="6"
            />

            <button class="btn-verify" @click="verifyOtp">Verifikasi</button>

            <!-- 🔁 Tombol kecil Kirim Ulang -->
            <button class="btn-resend" @click="resetOtpRequest">
              Kirim Ulang
            </button>
          </div>
        </transition>
      </div>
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
import { ref } from "vue";

const props = defineProps(["formData"]);
const emit = defineEmits(["next", "error"]);

const otpRequested = ref(false);
const generatedOtp = ref("");
const otpInput = ref("");
const contractId = props.formData.contractId;

// === Custom Alert State ===
const showAlert = ref(false);
const alertMessage = ref("");
const alertType = ref("info"); // success | error | info

function showCustomAlert(message, type = "info") {
  alertMessage.value = message;
  alertType.value = type;
  showAlert.value = true;
}

function closeAlert() {
  showAlert.value = false;
}

// === Fungsi untuk minta OTP ===
async function requestOtp() {
  if (!contractId) {
    showCustomAlert("Contract ID tidak ditemukan.", "error");
    return;
  }

  try {
    const res = await fetch(
      `http://localhost:8080/request-otp?contractId=${contractId}`,
      { method: "POST", headers: { "Content-Type": "application/json" } }
    );
    const json = await res.json();

    if (json.code === 200 && json.data?.otpCode) {
      generatedOtp.value = json.data.otpCode;
      otpRequested.value = true;
      showCustomAlert(
        `OTP berhasil dikirim ke nomor terdaftar.\nKode OTP: ${generatedOtp.value}`,
        "success"
      );
    } else {
      showCustomAlert("Gagal mengirim OTP. Coba lagi.", "error");
    }
  } catch (err) {
    showCustomAlert("Terjadi kesalahan saat meminta OTP.", "error");
    console.error(err);
  }
}

// === Fungsi untuk verifikasi OTP ===
async function verifyOtp() {
  try {
    const res = await fetch(
      `http://localhost:8080/validate-otp?contractId=${contractId}&otpCode=${otpInput.value}`,
      { method: "POST", headers: { "Content-Type": "application/json" } }
    );

    const json = await res.json();

    if (json.code === 200) {
      showCustomAlert("Verifikasi OTP berhasil!", "success");
      setTimeout(() => emit("next"), 1000);
    } else {
      showCustomAlert(json.data || "Kode OTP salah.", "error");
    }
  } catch (err) {
    showCustomAlert("Terjadi kesalahan saat verifikasi OTP.", "error");
    console.error(err);
  }
}

// === Fungsi untuk reset agar bisa kirim ulang ===
function resetOtpRequest() {
  otpRequested.value = false;
  otpInput.value = "";
  showCustomAlert("Kamu bisa request OTP ulang sekarang.", "info");
}
</script>

<style scoped>
/* === Wrapper === */
.form-wrapper {
  display: flex;
  justify-content: center;
  align-items: center;
}

/* === Card === */
.card {
  background: #ffffff;
  padding: 2.5rem 2.8rem;
  border-radius: 20px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.08);
  width: 100%;
  max-width: 420px;
  text-align: center;
  transition: all 0.35s ease;
  position: relative;
  overflow: hidden;
}

/* === Text === */
.title {
  font-size: 1.7rem;
  color: #2d3436;
  font-weight: 700;
  margin-bottom: 0.5rem;
}

.subtitle {
  color: #636e72;
  font-size: 0.95rem;
  margin-bottom: 1.8rem;
  line-height: 1.4;
}

/* === Buttons === */
.btn-request,
.btn-verify {
  width: 100%;
  padding: 0.9rem;
  border: none;
  border-radius: 12px;
  color: white;
  font-size: 1rem;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 4px 14px rgba(66, 185, 131, 0.3);
}

.btn-request {
  background: #42b983;
}

.btn-request:hover:not(:disabled) {
  background: #37a774;
  transform: translateY(-2px);
}

.btn-request:disabled {
  background-color: #a6d8be;
  cursor: not-allowed;
}

.btn-verify {
  background: #3498db;
  box-shadow: 0 4px 14px rgba(52, 152, 219, 0.3);
}

.btn-verify:hover {
  background: #2d86c8;
  transform: translateY(-2px);
}

/* 🔁 Tombol Kirim Ulang */
.btn-resend {
  background: none;
  border: none;
  color: #3498db;
  font-size: 0.9rem;
  margin-top: 0.6rem;
  cursor: pointer;
  transition: color 0.25s ease;
}

.btn-resend:hover {
  color: #1e6eb7;
  text-decoration: underline;
}

/* === OTP Section === */
.otp-section {
  display: flex;
  flex-direction: column;
  gap: 1.2rem;
  text-align: center;
}

.otp-input-section {
  margin-top: 1.5rem;
  display: flex;
  flex-direction: column;
  gap: 1rem;
  align-items: center;
}

.otp-label {
  font-weight: 600;
  color: #2d3436;
  letter-spacing: 0.5px;
}

.otp-input {
  width: 65%;
  padding: 0.7rem;
  font-size: 1.3rem;
  letter-spacing: 6px;
  text-align: center;
  border: 2px solid #dfe6e9;
  border-radius: 10px;
  outline: none;
  transition: all 0.25s ease;
}

.otp-input:focus {
  border-color: #42b983;
  box-shadow: 0 0 6px rgba(66, 185, 131, 0.3);
  background: #f9fffb;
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
