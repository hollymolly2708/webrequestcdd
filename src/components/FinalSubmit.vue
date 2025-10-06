<template>
  <div>
    <h2>Konfirmasi Submit</h2>
    <pre>{{ formData }}</pre>

    <button @click="submitForm" :disabled="isSubmitted">
      {{ isSubmitted ? "Data Terkirim" : "Submit" }}
    </button>

    <button v-if="isSubmitted" @click="backToContractForm">
      Kembali ke form contract
    </button>
  </div>
</template>

<script setup>
import { ref } from "vue";
import axios from "axios";

const props = defineProps(["formData"]);
const emit = defineEmits(["next", "back"]);

const isSubmitted = ref(false);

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
    alert("✅ Data berhasil dikirim ke backend!");
    isSubmitted.value = true; // matikan tombol submit & tampilkan tombol kembali
  } catch (error) {
    console.error("❌ Gagal mengirim data:", error);
    alert("Terjadi kesalahan saat submit");
  }
}

function backToContractForm() {
  emit("back"); // panggil parent agar kembali ke form sebelumnya
}
</script>

<style scoped>
button {
  margin: 5px;
  padding: 6px 12px;
  border: none;
  background-color: #3498db;
  color: white;
  border-radius: 5px;
  cursor: pointer;
}

button:disabled {
  background-color: #95a5a6;
  cursor: not-allowed;
}
</style>
