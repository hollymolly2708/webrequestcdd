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
  </div>
</template>

<script setup>
import { reactive, ref } from 'vue'
import axios from 'axios'

const props = defineProps(['formData'])
const emit = defineEmits(['next', 'error'])

const localData = reactive(props.formData)
const loading = ref(false)

async function validateContract() {
  if (!localData.contractNumber) return
  loading.value = true
  try {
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
.form-wrapper {
  display: flex;
  justify-content: center;
  align-items: center;
 
}


.card {
  background: white;
  padding: 3rem 2.5rem;
  border-radius: 16px;
  box-shadow: 0 12px 32px rgba(0, 0, 0, 0.08);
  width: 100%;
  max-width: 420px;
  text-align: center;
}

.icon {
  font-size: 2.5rem;
  margin-bottom: 1rem;
}

.title {
  margin-bottom: 0.8rem;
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
  padding: 0.85rem 1.2rem;
  border: 1.5px solid #ccc;
  border-radius: 12px;
  font-size: 1.05rem;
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
  box-shadow: 0 0 6px rgba(66, 185, 131, 0.35);
}

.btn {
  width: 100%;
  margin-top: 1.8rem;
  background-color: #42b983;
  color: white;
  border: none;
  padding: 1rem;
  border-radius: 12px;
  font-size: 1.1rem;
  font-weight: 600;
  cursor: pointer;
  transition: background-color 0.3s ease, transform 0.2s ease;
  box-shadow: 0 6px 14px rgba(66, 185, 131, 0.4);
  user-select: none;
}

.btn:hover:not(:disabled) {
  background-color: #369c6f;
  transform: translateY(-2px);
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
