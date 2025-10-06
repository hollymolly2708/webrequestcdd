<template>
    <div>
        <h2>Masukkan Contract Number </h2>
        <input v-model="localData.contractNumber" placeholder="Contract Number" />
        <button @click="validateContract">Selanjutnya</button>
    </div>
</template>

<script setup>
import { reactive } from 'vue'
import axios from 'axios'

const props = defineProps(["formData"])
const emit = defineEmits(["next", "error"])

const localData = reactive(props.formData)

async function validateContract() {
  try {
    const response = await axios.get('http://localhost:8080/validate', {
      params: { contractNumber: localData.contractNumber }
    })

    if (response.data.data === false) {
      emit("next")
    } else {
      emit("error", "Contract Number Sudah ada")
    }
  } catch (error) {
    console.error(error)
    emit("error", "Terjadi kesalahan saat validasi")
  }
}
</script>
