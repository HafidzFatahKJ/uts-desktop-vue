<template>
  <div class="container">
    <h1>Data Penjualan</h1>
    
    <div class="info-mahasiswa">
      <p>Hafidz Fatah K.J</p>
      <p>IF-B Semester 3 | Pemrograman Berbasis Platform Desktop B1</p>
      <p>Dosen: Moh. Anshori Aris Widya, M.Kom</p>
    </div>

    <div class="card-wrapper">
      <div class="card" v-for="(jumlah, namaKategori) in listKategori" :key="namaKategori">
        <h3>{{ namaKategori }}</h3>
        <p>{{ jumlah }} Transaksi</p>
      </div>
    </div>

    <div class="grafik-wrapper">
      <Line :data="dataGrafik" :options="opsiGrafik" />
    </div>

    <input 
      type="text" 
      v-model="teksCari" 
      @input="cariData"
      placeholder="Cari nama produk, pelanggan, atau kategori..." 
      class="search-box"
    >

    <div id="tabel-container"></div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { TabulatorFull as Tabulator } from 'tabulator-tables'
import { Line } from 'vue-chartjs'
import { Chart as ChartJS, CategoryScale, LinearScale, PointElement, LineElement, Title, Tooltip, Legend, Filler } from 'chart.js'
import 'tabulator-tables/dist/css/tabulator.min.css'

ChartJS.register(CategoryScale, LinearScale, PointElement, LineElement, Title, Tooltip, Legend, Filler)

let dataTransaksi = ref([])
let teksCari = ref('')
let tabelTabulator = null
let listKategori = ref({})
let dataGrafik = ref({ labels: [], datasets: [] })

let opsiGrafik = {
  responsive: true,
  plugins: {
    title: { display: true, text: 'Transaksi per Tahun' }
  }
}

async function ambilData() {
  try {
    let respon = await fetch(import.meta.env.BASE_URL + 'data/penjualan.json')
    let hasilJson = await respon.json()
    dataTransaksi.value = hasilJson
    
    // panggil fungsi buat render tampilan
    bikinTabel()
    hitungKategori()
    siapkanGrafik()
  } catch (error) {
    alert("Gagal ambil data: " + error)
  }
}

function hitungKategori() {
  let tempKategori = {}
  
  // looping buat ngitung ada berapa transaksi per kategori
  for (let i = 0; i < dataTransaksi.value.length; i++) {
    let kat = dataTransaksi.value[i].produk.kategori
    
    if (tempKategori[kat] == undefined) {
      tempKategori[kat] = 1
    } else {
      tempKategori[kat] = tempKategori[kat] + 1
    }
  }
  
  listKategori.value = tempKategori
}

function siapkanGrafik() {
  let tempTahun = {}
  
  // pisahin tahun dari string tanggal formatnya DD-MM-YYYY
  for (let i = 0; i < dataTransaksi.value.length; i++) {
    let tanggalLengkap = String(dataTransaksi.value[i].Penjualan.Tanggal)
    let ambilTahun = tanggalLengkap.split('-')[2]
    
    if (tempTahun[ambilTahun] == undefined) {
      tempTahun[ambilTahun] = 1
    } else {
      tempTahun[ambilTahun] = tempTahun[ambilTahun] + 1
    }
  }

  let daftarTahun = []
  for (let tahun in tempTahun) {
    daftarTahun.push(tahun)
  }
  daftarTahun.sort()

  let daftarJumlah = []
  for (let i = 0; i < daftarTahun.length; i++) {
    daftarJumlah.push(tempTahun[daftarTahun[i]])
  }

  dataGrafik.value = {
    labels: daftarTahun,
    datasets: [
      {
        label: 'Jumlah Transaksi',
        backgroundColor: 'rgba(75, 192, 192, 0.5)',
        borderColor: 'rgba(75, 192, 192, 1)',
        data: daftarJumlah,
        fill: true
      }
    ]
  }
}

function bikinTabel() {
  if (tabelTabulator != null) {
    tabelTabulator.destroy()
  }

  // setting library tabulator
  tabelTabulator = new Tabulator("#tabel-container", {
    data: dataTransaksi.value,
    layout: "fitColumns",
    pagination: true,
    paginationSize: 10,
    columns: [
      { title: "ID", field: "ID" },
      { title: "Nama Pelanggan", field: "pelanggan" },
      { title: "Nama Produk", field: "produk.nama" },
      { title: "Jumlah", field: "produk.Harga.Jumlah" },
      { title: "Kategori", field: "produk.kategori" },
      { title: "Harga Satuan", field: "produk.Harga.harga_satuan" },
      { title: "Harga Total", field: "produk.Harga.Total" },
      { title: "Status", field: "Penjualan.status" },
      { title: "Tanggal", field: "Penjualan.Tanggal" }
    ]
  })
}

function cariData() {
  if (tabelTabulator == null) {
    return
  }
  
  let kataKunci = teksCari.value.toLowerCase()
  
  // filter tabel berdasarkan keyword yang diketik
  if (kataKunci != "") {
    tabelTabulator.setFilter(function(data) {
      let produk = String(data.produk.nama).toLowerCase()
      let pelanggan = String(data.pelanggan).toLowerCase()
      let kategori = String(data.produk.kategori).toLowerCase()
      
      if (produk.includes(kataKunci) || pelanggan.includes(kataKunci) || kategori.includes(kataKunci)) {
        return true
      } else {
        return false
      }
    })
  } else {
    tabelTabulator.clearFilter()
  }
}

onMounted(() => {
  ambilData()
})
</script>

<style>
body, #app {
  background-color: #ffffff;
  color: #000000;
  margin: 0;
  padding: 0;
}

h1 {
  color: #333333;
}

.info-mahasiswa {
  margin-bottom: 20px;
  font-size: 14px;
  color: #555;
  line-height: 1.5;
}

.info-mahasiswa p {
  margin: 2px 0;
}

.container {
  max-width: 1000px;
  margin: 30px auto;
  padding: 0 20px;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

.search-box {
  padding: 10px;
  width: 100%;
  max-width: 400px;
  margin-bottom: 15px;
  border: 1px solid #ccc;
  border-radius: 5px;
  background-color: white;
  color: black;
}

.card-wrapper {
  display: flex;
  gap: 15px;
  flex-wrap: wrap;
  margin-bottom: 30px;
}

.card {
  background-color: #f9f9f9; 
  border: 1px solid #ccc;
  padding: 15px 25px;
  border-radius: 4px;
  text-align: center;
  box-shadow: 1px 1px 3px rgba(0,0,0,0.1);
}

.card h3 {
  margin: 0 0 10px 0;
  font-size: 16px;
  color: #333;
}

.card p {
  margin: 0;
  font-weight: bold;
  color: #4bc0c0;
}

.grafik-wrapper {
  width: 100%;
  max-width: 600px;
  margin-bottom: 40px;
}

#tabel-container .tabulator {
  background-color: white;
  border: 1px solid #ccc;
}

#tabel-container .tabulator-header {
  background-color: #f0f0f0;
  border-bottom: 2px solid #ccc;
  color: black;
  font-weight: bold;
}

#tabel-container .tabulator-header .tabulator-col {
  border-right: 1px solid #ccc;
  background-color: #f0f0f0;
}

#tabel-container .tabulator-row {
  background-color: white;
  border-bottom: 1px solid #eee;
}

#tabel-container .tabulator-row.tabulator-row-even {
  background-color: #fafafa;
}

#tabel-container .tabulator-row .tabulator-cell {
  border-right: 1px solid #eee;
  color: black;
  font-size: 14px;
}

#tabel-container .tabulator-footer {
  background-color: #f0f0f0;
  border-top: 1px solid #ccc;
  color: black;
}
</style>