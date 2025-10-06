<template>
    <div>
        <h2>Form Perubahan Tanggal Jatuh Tempo</h2>
        <input v-model="localData.name" placeholder="Nama" />
        <input v-model="localData.nik" placeholder="NIK" />
        <input v-model="localData.address" placeholder="Alamat" />
        <input type="date" v-model="localData.contractDate" />
        <input type="date" v-model="localData.birthDate" />

        <label>
            <input type="checkbox" v-model="agreement"/> Saya setuju
        </label>

        <button :disabled="!agreement" @click="emit('next')">Selanjutnya</button>
    </div>
</template>

<script setup>
import {reactive, ref} from 'vue'

const props = defineProps(["formData"])
const emit = defineEmits(["next"])
const localData = reactive(props.formData)
const agreement = ref(false)
</script>