<template>
  <div class="form-wrapper">
    <div class="card">
      <h2 class="title">Verifikasi OTP</h2>
      <p class="subtitle">Silakan minta OTP terlebih dahulu untuk melanjutkan</p>

      <div class="otp-section">
        <button
          class="btn-request"
          @click="requestOtp"
          :disabled="otpRequested"
        >
          {{ otpRequested ? "OTP Telah Dikirim" : "Kirim OTP" }}
        </button>

        <transition name="fade">
          <div v-if="otpRequested" class="otp-input-section">
            <label for="otp" class="otp-label">Masukkan OTP</label>
            <input
              id="otp"
              v-model="otpInput"
              placeholder="••••"
              class="otp-input"
              maxlength="6"
            />
            <button class="btn-verify" @click="verifyOtp">Verifikasi</button>
          </div>
        </transition>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from "vue";

const props = defineProps(["formData"]);
console.log("Props di OtpForm:", props.formData)
const emit = defineEmits(["next", "error"]);

// state OTP
const otpRequested = ref(false);
const generatedOtp = ref("");
const otpInput = ref("");
const contractId = props.formData.contractId;

// request OTP dari backend menggunakan contractId terbaru dari parent
async function requestOtp() {
 
  console.log("ContractId saat request:", contractId);

  if (!contractId) {
    alert("Contract ID tidak ditemukan.");
    return;
  }

  try {
    const res = await fetch(
      `http://localhost:8080/request-otp?contractId=${contractId}`,
      {
        method: "POST",
        headers: { "Content-Type": "application/json" }
      }
    );

    const json = await res.json();

    if (json.code === 200 && json.data?.otpCode) {
      generatedOtp.value = json.data.otpCode;
      otpRequested.value = true;
          alert(`OTP berhasil dikirim ke nomor terdaftar. Kode OTP: ${generatedOtp.value}`);
    } else {
      alert("Gagal mengirim OTP. Coba lagi.");
    }
  } catch (err) {
    alert("Terjadi kesalahan saat meminta OTP.");
    console.error(err);
  }
}

// verifikasi OTP
async function verifyOtp() {
  const contractId = props.formData.contractId;
  try{
    const res = await fetch(`http://localhost:8080/validate-otp?contractId=${contractId}&otpCode=${otpInput.value}`,
    {
      method: "POST",
      headers: { "Content-Type": "application/json"}
    }
    );

    const json = await res.json();

    if(json.code == 200){
      alert("Verifikasi OTP berhasil");
      emit("next");
    } else{
      alert(json.data)
    }
  } catch (err) {
    alert("Terjadi kesalahan saat verifikasi OTP.");
    console.error(err);
  }

 
}
</script>

<style scoped>
.form-wrapper {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 80vh;
  background: linear-gradient(135deg, #f0fdf4, #ffffff);
}

.card {
  background: #ffffff;
  padding: 2rem 2.5rem;
  border-radius: 16px;
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.08);
  width: 100%;
  max-width: 420px;
  transition: all 0.3s ease;
}

.card:hover {
  transform: translateY(-3px);
}

.title {
  text-align: center;
  color: #333;
  font-size: 1.6rem;
  margin-bottom: 0.5rem;
}

.subtitle {
  text-align: center;
  color: #777;
  font-size: 0.95rem;
  margin-bottom: 1.5rem;
}

.otp-section {
  text-align: center;
}

.btn-request {
  background-color: #42b983;
  color: white;
  border: none;
  padding: 0.9rem 1.4rem;
  border-radius: 10px;
  font-size: 1rem;
  cursor: pointer;
  transition: all 0.3s ease;
  width: 100%;
}

.btn-request:hover:not(:disabled) {
  background-color: #36a973;
}

.btn-request:disabled {
  background-color: #a6d8be;
  cursor: not-allowed;
}

.otp-input-section {
  margin-top: 1.5rem;
  display: flex;
  flex-direction: column;
  gap: 0.8rem;
  align-items: center;
}

.otp-label {
  font-weight: 600;
  color: #555;
}

.otp-input {
  width: 60%;
  padding: 0.6rem;
  font-size: 1.2rem;
  letter-spacing: 5px;
  text-align: center;
  border: 2px solid #dcdcdc;
  border-radius: 8px;
  outline: none;
  transition: all 0.25s ease;
}

.otp-input:focus {
  border-color: #42b983;
  background: #f9fffa;
}

.btn-verify {
  background-color: #3498db;
  color: white;
  border: none;
  padding: 0.8rem 1.3rem;
  border-radius: 10px;
  font-size: 1rem;
  cursor: pointer;
  transition: all 0.3s ease;
  width: 100%;
}

.btn-verify:hover {
  background-color: #2980b9;
}

.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease;
}
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>
