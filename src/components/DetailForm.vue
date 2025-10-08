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

      <div class="search-section">
        <input
          v-model="contractNumber"
          type="text"
          placeholder="Masukkan nomor kontrak"
          class="input"
        />
        <button class="btn" @click="fetchContract">Selanjutnya</button>
      </div>

      <div v-if="errorMessage" class="error">{{ errorMessage }}</div>
      <div v-if="loading" class="loading">Memuat data...</div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const contractNumber = ref('')
const data = ref({})
const loading = ref(false)
const errorMessage = ref('')

const fetchContract = async () => {
  if (!contractNumber.value) {
    errorMessage.value = 'Nomor kontrak tidak boleh kosong'
    return
  }

  loading.value = true
  errorMessage.value = ''

  try {
    const res = await fetch(
      `http://localhost:8080/detail-contract?contractNumber=${contractNumber.value}`
    )
    const json = await res.json()

    if (json.code === 200 && json.data) {
      data.value = json.data
    } else {
      data.value = {}
      errorMessage.value = 'Data tidak ditemukan'
    }
  } catch (err) {
    console.error(err)
    errorMessage.value = 'Terjadi kesalahan saat mengambil data'
  } finally {
    loading.value = false
  }
}

const formatDate = (dateStr) => {
  if (!dateStr) return ''
  const date = new Date(dateStr)
  return date.toLocaleDateString('id-ID', {
    day: '2-digit',
    month: 'long',
    year: 'numeric'
  })
}
</script>

<style scoped>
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
  text-align: right;
  margin-top: 2rem;
}

.name-line {
  margin-bottom: 0.3rem;
}

.search-section {
  margin-top: 2rem;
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
}

.btn:hover {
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
