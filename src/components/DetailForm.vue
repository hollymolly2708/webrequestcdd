<template>
  <div class="wrapper">
    <div class="letter-card">
      <h2 class="title">SURAT PERMOHONAN PERUBAHAN TANGGAL JATUH TEMPO</h2>

      <p>Saya yang bertanda tangan di bawah ini:</p>

      <table class="info-table">
        <tr>
          <td>Nama</td>
          <td>: {{ data.nama || '..................................................' }}</td>
        </tr>
        <tr>
          <td>NIK</td>
          <td>: {{ data.nik || '..................................................' }}</td>
        </tr>
        <tr>
          <td>Alamat</td>
          <td>: {{ data.alamat || '..................................................' }}</td>
        </tr>
      </table>

      <p>
        Selaku debitur/konsumen penerima fasilitas pembiayaan dari
        <b>PT Federal International Finance</b>, yang terikat dalam Perjanjian Pembiayaan
        Nomor Kontrak <b>{{ data.contractNumber || '............................' }}</b>,
        tanggal <b>{{ formatDate(data.tanggalKontrak) || '..................' }}</b>,
        dengan ini mengajukan permohonan sebagai berikut:
      </p>

      <ol>
        <li>
          Bahwa saya selaku debitur/konsumen
          <b>mengajukan permohonan perubahan tanggal jatuh tempo pembayaran angsuran</b>
          dalam Perjanjian Pembiayaan tersebut, dari yang semula jatuh pada tanggal
          <b>1 (satu)</b> menjadi setiap tanggal <b>4 (empat)</b> setiap bulannya.
        </li>
        <li>
          Saya memahami dan menyetujui bahwa perubahan tanggal jatuh tempo ini
          <b>tidak menghapus, mengurangi, maupun meniadakan kewajiban saya</b> untuk tetap
          melakukan pembayaran angsuran tepat waktu kepada PT Federal International Finance.
        </li>
        <li>
          Saya bersedia melaksanakan pembayaran angsuran sesuai tanggal jatuh tempo yang baru
          (<b>tanggal 4</b>) tanpa perlu adanya pemberitahuan, peringatan, maupun teguran dari
          pihak manapun, termasuk dari lembaga peradilan.
        </li>
        <li>
          Permohonan ini saya ajukan dengan penuh kesadaran, tanpa adanya paksaan dari pihak
          manapun, dan berlaku sejak tanggal permohonan surat ini saya ajukan kepada
          PT Federal International Finance.
        </li>
      </ol>

      <p>
        Demikian surat permohonan ini saya buat dengan sebenar-benarnya untuk dapat
        dipertimbangkan sebagaimana mestinya.
      </p>

      <div class="signature">
        <p>Debitur/Konsumen,</p>
        <br /><br /><br />
        <p class="name-line">{{ data.nama || '..................................' }}</p>
        <p><b>NAMA - TTD</b></p>
      </div>

      <div class="checkbox-container">
        <input type="checkbox" id="agreement" v-model="isChecked" />
        <label for="agreement">Saya setuju dengan syarat dan ketentuan</label>
      </div>

      <div class="search-section">
        <button 
          class="btn" 
          @click="fetchContract" 
          :disabled="!isChecked || !isDataLoaded || loading"
        >
          {{ loading ? "Memuat..." : "Selanjutnya" }}
        </button>
      </div>

      <div v-if="errorMessage" class="error">{{ errorMessage }}</div>
      </div>
  </div>
</template>

<script setup>
import { reactive, ref, watch } from 'vue';

// Props & emit
const props = defineProps(["formData"]);
const emit = defineEmits(['next', 'error', 'update:formData']); // Tambahkan update:formData

// Reactive state for form data
const data = reactive({
  nama: '',
  nik: '',
  alamat: '',
  contractNumber: '',
  tanggalKontrak: ''
});

const loading = ref(false);
const errorMessage = ref('');
const isChecked = ref(false);
const isDataLoaded = ref(false); // <-- State baru untuk status data

// Fetch contract detail from API
async function fetchContractDetail(contractNumber) {
  if (!contractNumber) {
    errorMessage.value = '';
    isDataLoaded.value = false;
    Object.assign(data, {
      nama: '',
      nik: '',
      alamat: '',
      contractNumber: '',
      tanggalKontrak: ''
    });
    return;
  }

  loading.value = true;
  errorMessage.value = '';
  isDataLoaded.value = false;

  try {
    const res = await fetch(`http://localhost:8080/detail-contract?contractNumber=${contractNumber}`);
    const json = await res.json();

    if (json.code === 200 && json.data) {
      Object.assign(data, json.data);

      // Membuat objek baru untuk di-emit
      const updatedFormData = {
        ...props.formData,
        contractId: json.data.contractId || '', // <-- contractId terpenting
        name: json.data.nama || '',
        nik: json.data.nik || '',
        address: json.data.alamat || '',
        contractNumber,
        contractDate: json.data.tanggalKontrak || ''
      };
      
      // Update formData di parent (App.vue)
      emit('update:formData', updatedFormData);
      
      isDataLoaded.value = true;
      errorMessage.value = '';
    } else {
      errorMessage.value = 'Data tidak ditemukan';
      isDataLoaded.value = false;
      Object.assign(data, {
        nama: '',
        nik: '',
        alamat: '',
        contractNumber: '',
        tanggalKontrak: ''
      });
    }
  } catch (err) {
    errorMessage.value = 'Terjadi kesalahan saat mengambil data';
    isDataLoaded.value = false;
  } finally {
    loading.value = false;
  }
}

// Watch perubahan nomor kontrak dari parent props dan fetch data baru
watch(
  () => props.formData.contractNumber,
  (newContractNumber) => {
    fetchContractDetail(newContractNumber);
  },
  { immediate: true }
);

// Format tanggal ke format lokal Indonesia
const formatDate = (dateStr) => {
  if (!dateStr) return '';
  const date = new Date(dateStr);
  return date.toLocaleDateString('id-ID', {
    day: '2-digit',
    month: 'long',
    year: 'numeric'
  });
};

// Tombol Selanjutnya
function fetchContract() {
  // Hanya lanjut jika checkbox dicentang DAN data sudah dimuat
  if (!isChecked.value || !isDataLoaded.value) return; 
  
  errorMessage.value = '';
  emit('next');
}
</script>

<style scoped>
/* Style sama seperti kode asli */
.wrapper {
  display: flex;
  justify-content: center;
  padding: 3rem 1rem;
  background: #fdfdfd;
}

.letter-card {
  background: white;
  padding: 2rem 3rem;
  border-radius: 12px;
  box-shadow: 0 6px 20px rgba(0, 0, 0, 0.08);
  max-width: 800px;
  font-family: "Times New Roman", serif;
  line-height: 1.7;
}

.title {
  text-align: center;
  text-transform: uppercase;
  font-weight: bold;
  margin-bottom: 1.5rem;
}

.info-table {
  margin-bottom: 1rem;
  width: 100%;
}

.info-table td {
  padding: 4px 8px;
  vertical-align: top;
}

ol {
  margin-left: 1.3rem;
  margin-bottom: 1.5rem;
}

.signature {
  text-align: left;
}

.name-line {
  margin-bottom: 0.3rem;
}

.checkbox-container {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  margin: 2rem 0 1rem;
  font-size: 1rem;
  line-height: 1.4;
}

.checkbox-container input[type="checkbox"] {
  width: 18px;
  height: 18px;
  cursor: pointer;
}

.checkbox-container label {
  cursor: pointer;
  user-select: none;
}

.search-section {
  display: flex;
  gap: 0.5rem;
  align-items: center;
}

.input {
  flex: 1;
  padding: 0.6rem 1rem;
  border: 1.5px solid #ccc;
  border-radius: 6px;
  outline: none;
}

.btn {
  background-color: #42b983;
  color: white;
  border: none;
  padding: 0.6rem 1.2rem;
  border-radius: 6px;
  cursor: pointer;
  transition: background-color 0.3s;
}

.btn:disabled {
  background-color: #ccc;
  cursor: not-allowed;
}

.btn:hover:not(:disabled) {
  background-color: #36a973;
}

.error {
  color: #e74c3c;
  margin-top: 1rem;
  text-align: center;
  font-weight: bold;
}

.loading {
  text-align: center;
  color: #666;
  margin-top: 1rem;
}
</style>