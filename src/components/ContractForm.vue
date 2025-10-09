<template>
  <div class="form-wrapper">
    <div class="card">
      <h2 class="title">Form Index</h2>
      <p class="subtitle">Masukkan nomor kontrak</p>

      <input
        v-model="localData.contractNumber"
        type="text"
        placeholder="Contract Number"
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
  </div>
</template>

<script setup>
import { reactive, ref } from 'vue'
import axios from 'axios'

const props = defineProps(['formData'])
const emit = defineEmits(['next', 'error'])

// Menggunakan reactive untuk data lokal yang berasal dari props
const localData = reactive(props.formData)
const loading = ref(false)

async function validateContract() {
  if (!localData.contractNumber) return
  loading.value = true
  try {
    // API Call untuk validasi
    const response = await axios.get('http://localhost:8080/validate', {
      params: { contractNumber: localData.contractNumber },
    })

    if (response.data.data === true) {
      emit('next')
    } else {
      alert("Contract number tidak valid");
    }
  } catch (error) {
    console.error(error)
    emit('error', 'Terjadi kesalahan saat validasi')
  } finally {
    loading.value = false
  }
}
</script>

<style scoped>
/* Style sama seperti kode asli */
.form-wrapper {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 80vh;
  background: linear-gradient(135deg, #e0f7fa, #ffffff);
}

.card {
  background: white;
  padding: 2rem 2.5rem;
  border-radius: 16px;
  box-shadow: 0 8px 20px rgba(0, 0, 0, 0.08);
  width: 100%;
  max-width: 420px;
  text-align: center;
  transition: transform 0.3s ease;
}

.card:hover {
  transform: translateY(-3px);
}

.title {
  margin-bottom: 0.5rem;
  font-size: 1.6rem;
  color: #333;
}

.subtitle {
  margin-bottom: 1.5rem;
  font-size: 0.95rem;
  color: #666;
}

.input {
  width: 100%;
  padding: 0.8rem 1rem;
  border: 1.5px solid #d0d0d0;
  border-radius: 8px;
  font-size: 1rem;
  outline: none;
  transition: border 0.2s ease, box-shadow 0.2s ease;
}

.input:focus {
  border-color: #42b983;
  box-shadow: 0 0 4px rgba(66, 185, 131, 0.3);
}

.btn {
  width: 100%;
  margin-top: 1.5rem;
  background-color: #42b983;
  color: white;
  border: none;
  padding: 0.8rem;
  border-radius: 8px;
  font-size: 1rem;
  cursor: pointer;
  transition: background 0.25s ease;
}

.btn:hover:not(:disabled) {
  background-color: #36a973;
}

.btn:disabled {
  background-color: #a6d8be;
  cursor: not-allowed;
}

.loader {
  display: inline-block;
  width: 20px;
  height: 20px;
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
</style>
