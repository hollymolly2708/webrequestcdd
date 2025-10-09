<template>
  <div class="form-wrapper">
    <div class="card">
      <h2 class="title">Konfirmasi Pengiriman Data</h2>
      <p class="subtitle">Periksa kembali data Anda sebelum dikirim</p>

      <div class="preview">
        <div class="field" v-for="(value, key) in formattedData" :key="key">
          <span class="label">{{ key }}</span>
          <span class="value">{{ value || '-' }}</span>
        </div>
      </div>

      <div class="actions">
        <button
          class="btn-submit"
          @click="submitForm"
          :disabled="isSubmitted"
        >
          {{ isSubmitted ? "✅ Data Terkirim" : "Kirim Data" }}
        </button>

        <button
          v-if="isSubmitted"
          class="btn-back"
          @click="backToContractForm"
        >
          🔄 Kembali ke Form Contract
        </button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from "vue";
import axios from "axios";

const props = defineProps(["formData"]);
const emit = defineEmits(["next", "back"]);

const isSubmitted = ref(false);

// Format data agar tampil rapi di UI
const formattedData = computed(() => ({
  "Nomor Kontrak": props.formData.contractNumber,
  "Nama": props.formData.name,
  "NIK": props.formData.nik,
  "Alamat": props.formData.address,
  "Tanggal Kontrak": props.formData.contractDate,
  "Tanggal Lahir": props.formData.birthDate,
}));

async function submitForm() {
  try {
    const response = await axios.post("http://localhost:8080/submit", {
      contractNumber: props.formData.contractNumber,
      name: props.formData.name,
      nik: props.formData.nik,
      alamat: props.formData.address,
      tanggalKontrak: props.formData.contractDate,
      tanggalLahir: props.formData.birthDate,
    });

    console.log("Response:", response.data);
    alert("✅ Data berhasil dikirim ke FIFWS!");
    isSubmitted.value = true;
  } catch (error) {
    console.error("❌ Gagal mengirim data:", error);
    alert("Terjadi kesalahan saat submit");
  }
}

function backToContractForm() {
  emit("back");
}
</script>

<style scoped>
/* Style sama seperti kode asli */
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
  max-width: 480px;
  transition: all 0.3s ease;
}

.card:hover {
  transform: translateY(-3px);
}

.title {
  text-align: center;
  color: #333;
  font-size: 1.6rem;
  margin-bottom: 0.3rem;
}

.subtitle {
  text-align: center;
  color: #777;
  margin-bottom: 1.5rem;
  font-size: 0.95rem;
}

.preview {
  background: #f8faf9;
  border-radius: 12px;
  padding: 1rem;
  margin-bottom: 1.5rem;
  border: 1px solid #e0e0e0;
}

.field {
  display: flex;
  justify-content: space-between;
  padding: 6px 0;
  border-bottom: 1px solid #eee;
}

.field:last-child {
  border-bottom: none;
}

.label {
  font-weight: 600;
  color: #555;
}

.value {
  color: #333;
  text-align: right;
  font-family: 'Inter', sans-serif;
}

.actions {
  display: flex;
  flex-direction: column;
  gap: 0.8rem;
}

.btn-submit {
  width: 100%;
  background-color: #42b983;
  color: white;
  border: none;
  padding: 0.9rem;
  border-radius: 10px;
  font-size: 1rem;
  cursor: pointer;
  transition: background 0.25s ease;
}

.btn-submit:hover:not(:disabled) {
  background-color: #36a973;
}

.btn-submit:disabled {
  background-color: #a6d8be;
  cursor: not-allowed;
}

.btn-back {
  width: 100%;
  background-color: #e9f5ff;
  color: #3498db;
  border: 1.5px solid #3498db;
  padding: 0.9rem;
  border-radius: 10px;
  font-size: 1rem;
  cursor: pointer;
  transition: all 0.25s ease;
}

.btn-back:hover {
  background-color: #3498db;
  color: white;
}
</style>