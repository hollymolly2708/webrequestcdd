<template>
  <div class="container">
   

    <component
      :is="currentStep"
      :formData="formData"
      @update:formData="val => formData = val"
      @next="goNext"
      @back="goBackToContractForm"
      @error="showError"
    />

    <p v-if="errorMessage" style="color:red">{{ errorMessage }}</p>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import ContractForm from './components/ContractForm.vue'
import DetailForm from './components/DetailForm.vue'
import OtpForm from './components/OtpForm.vue'
import FinalSubmit from './components/FinalSubmit.vue'

const steps = [ContractForm, DetailForm, OtpForm, FinalSubmit]
const currentStepIndex = ref(0)
const currentStep = computed(() => steps[currentStepIndex.value])
const errorMessage = ref("")

// Menggunakan ref({}) untuk formData agar seluruh objek bisa di-reassign
const formData = ref({
  contractId: "",
  contractNumber: "",
  name: "",
  nik: "",
  address: "",
  contractDate: "",
  birthDate: "",
  otp: ""
})

// Fungsi lanjut ke step berikutnya
function goNext() {
  errorMessage.value = ""
  if (currentStepIndex.value < steps.length - 1) {
    currentStepIndex.value++
  }
}

// Fungsi kembali ke form kontrak (step awal)
function goBackToContractForm() {
  currentStepIndex.value = 0
  // Reset formData saat kembali ke awal
  formData.value = {
    contractId: "",
    contractNumber: "",
    name: "",
    nik: "",
    address: "",
    contractDate: "",
    birthDate: "",
    otp: ""
  }
}

// Menampilkan error dari komponen anak
function showError(msg) {
  errorMessage.value = msg
}
</script>

<style>
.container {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  padding: 20px;
  background-color: #f9f9f9;
  font-family: sans-serif;
}
input,
button {
  display: block;
  margin: 10px 0;
  padding: 8px;
  width: 100%;
}

button {
  background: #42b983;
  color: white;
  border: none;
  cursor: pointer;
}

button:disabled {
  background: #ccc;
  cursor: not-allowed;
}
</style>