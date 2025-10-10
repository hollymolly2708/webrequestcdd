<template>
  <div class="form-wrapper">
    <div class="card">
      <h2 class="title">Verifikasi OTP</h2>
      <p class="subtitle">
        Silakan minta OTP terlebih dahulu untuk melanjutkan proses verifikasi
      </p>

      <div class="otp-section">
        <!-- 🔘 Tombol utama request OTP -->
        <button
          class="btn-request"
          @click="requestOtp"
          :disabled="otpRequested"
        >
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

// === Fungsi untuk minta OTP ===
async function requestOtp() {
  if (!contractId) {
    alert("Contract ID tidak ditemukan.");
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
      alert(
        `OTP berhasil dikirim ke nomor terdaftar.\nKode OTP: ${generatedOtp.value}`
      );
    } else {
      alert("Gagal mengirim OTP. Coba lagi.");
    }
  } catch (err) {
    alert("Terjadi kesalahan saat meminta OTP.");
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
      alert("Verifikasi OTP berhasil");
      emit("next");
    } else {
      alert(json.data);
    }
  } catch (err) {
    alert("Terjadi kesalahan saat verifikasi OTP.");
    console.error(err);
  }
}

// === Fungsi untuk reset agar bisa kirim ulang ===
function resetOtpRequest() {
  otpRequested.value = false;
  otpInput.value = "";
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

.card::before {
  content: "";
  position: absolute;
  top: -60%;
  left: -40%;
  width: 180%;
  height: 200%;
  background: radial-gradient(circle at top, #d6f5ef, transparent 60%);
  z-index: 0;
  opacity: 0.4;
}

.card * {
  position: relative;
  z-index: 1;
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

/* === Animation === */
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
