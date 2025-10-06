<template>
  <div class="form-wrapper">
    <div class="card">
      <h2 class="title">Form Perubahan Tanggal Jatuh Tempo</h2>
      <p class="subtitle">Isi data pribadi Anda dengan benar untuk melanjutkan</p>

      <div class="form-group">
        <label>Nama</label>
        <input v-model="localData.name" type="text" placeholder="Nama lengkap" class="input" />
      </div>

      <div class="form-group">
        <label>NIK</label>
        <input v-model="localData.nik" type="text" placeholder="Nomor Induk Kependudukan" class="input" />
      </div>

      <div class="form-group">
        <label>Alamat</label>
        <textarea v-model="localData.address" placeholder="Alamat lengkap" class="textarea"></textarea>
      </div>

      <div class="form-row">
        <div class="form-group">
          <label>Tanggal Kontrak</label>
          <input v-model="localData.contractDate" type="date" class="input" />
        </div>

        <div class="form-group">
          <label>Tanggal Lahir</label>
          <input v-model="localData.birthDate" type="date" class="input" />
        </div>
      </div>

      <div class="agreement">
        <label class="checkbox">
          <input type="checkbox" v-model="agreement" />
          <span>Saya setuju dengan ketentuan yang berlaku</span>
        </label>
      </div>

      <button
        class="btn"
        :disabled="!agreement"
        @click="emit('next')"
      >
        Selanjutnya
      </button>
    </div>
  </div>
</template>

<script setup>
import { reactive, ref } from 'vue'

const props = defineProps(['formData'])
const emit = defineEmits(['next'])

const localData = reactive(props.formData)
const agreement = ref(false)
</script>

<style scoped>
.form-wrapper {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 80vh;
  background: linear-gradient(135deg, #f1fdf8, #ffffff);
}

.card {
  background: white;
  padding: 2rem 2.5rem;
  border-radius: 16px;
  box-shadow: 0 8px 20px rgba(0, 0, 0, 0.08);
  width: 100%;
  max-width: 480px;
  transition: transform 0.3s ease;
}

.card:hover {
  transform: translateY(-3px);
}

.title {
  font-size: 1.6rem;
  color: #333;
  margin-bottom: 0.4rem;
  text-align: center;
}

.subtitle {
  text-align: center;
  font-size: 0.95rem;
  color: #666;
  margin-bottom: 1.5rem;
}

.form-group {
  margin-bottom: 1rem;
}

.form-group label {
  display: block;
  margin-bottom: 0.3rem;
  font-weight: 600;
  color: #444;
}

.input,
.textarea {
  width: 100%;
  padding: 0.8rem 1rem;
  border: 1.5px solid #d0d0d0;
  border-radius: 8px;
  font-size: 1rem;
  outline: none;
  transition: border 0.2s ease, box-shadow 0.2s ease;
}

.input:focus,
.textarea:focus {
  border-color: #42b983;
  box-shadow: 0 0 4px rgba(66, 185, 131, 0.3);
}

.textarea {
  resize: none;
  min-height: 80px;
}

.form-row {
  display: flex;
  gap: 1rem;
}

.agreement {
  margin-top: 1rem;
  margin-bottom: 1.2rem;
  display: flex;
  align-items: center;
  justify-content: center;
}

.checkbox {
  display: flex;
  align-items: center;
  gap: 8px;
  color: #555;
  font-size: 0.9rem;
}

.checkbox input {
  accent-color: #42b983;
  transform: scale(1.2);
}

.btn {
  width: 100%;
  background-color: #42b983;
  color: white;
  border: none;
  padding: 0.9rem;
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
</style>
