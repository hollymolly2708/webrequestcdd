<template>
    <div>
        <h2>Verifikasi OTP</h2>
        <button @click="requestOtp">Request OTP</button>

        <div v-if="otpRequested">
            <input v-model="localData.otp" placeholder="Masukkan OTP" />
            <button @click="verifyOtp">Verifikasi OTP</button>
        </div>
    </div>
</template>

<script setup>
import {reactive, ref} from 'vue'

const props = defineProps(["formData"])
const emit = defineEmits(["next", "error"])
const localData = reactive(props.formData)
const otpRequested = ref(false)
let generatedOtp = "6789" //dummy OTP


function requestOtp(){
    otpRequested.value = true
    alert("OTP dikirim: " +generatedOtp) //simulasi OTP
}

function verifyOtp(){
    if(localData.otp === generatedOtp){
        emit("next")
    }else{
        emit("error", "OTP Tidak Valid")
    }
}

</script>