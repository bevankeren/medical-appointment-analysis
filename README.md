# Medical Appointment No-Show Analysis

Analisis data untuk memahami faktor-faktor yang menyebabkan pasien tidak hadir pada janji pertemuan dengan dokter di rumah sakit.

## Tentang Project

Dataset ini berisi **110.527 data** janji pertemuan medis dari rumah sakit di Brasil. Tujuan utama analisis ini adalah menjawab pertanyaan:

> **Mengapa pasien tidak hadir untuk janji pertemuan dengan dokter?**

Dari analisis ini, ditemukan beberapa insight menarik yang bisa membantu pihak rumah sakit dalam mengurangi angka ketidakhadiran pasien.

## Dataset

- **Sumber:** [Kaggle - Medical Appointment No Shows](https://www.kaggle.com/datasets/joniarroba/noshowappointments)
- **Jumlah data:** 110.527 baris, 14 kolom
- **Periode:** April - Juni 2016

### Kolom Dataset

| Kolom | Deskripsi |
|-------|-----------|
| PatientId | ID unik pasien |
| AppointmentID | ID unik appointment |
| Gender | Jenis kelamin (M/F) |
| ScheduledDay | Tanggal penjadwalan |
| AppointmentDay | Tanggal pertemuan |
| Age | Umur pasien |
| Neighbourhood | Lokasi rumah sakit |
| Scholarship | Penerima Bolsa Familia (0/1) |
| Hipertension | Riwayat hipertensi (0/1) |
| Diabetes | Riwayat diabetes (0/1) |
| Alcoholism | Riwayat alkoholisme (0/1) |
| Handcap | Tingkat disabilitas (0-4) |
| SMS_received | Menerima SMS pengingat (0/1) |
| No-show | Tidak hadir (Yes/No) |

## Temuan Utama

### 1. Jangka Waktu Tunggu Berpengaruh Besar
Pasien yang **tidak hadir** memiliki rata-rata waktu tunggu **~15 hari**, hampir 2x lipat dari pasien yang hadir (~8 hari). Semakin lama menunggu, semakin besar kemungkinan pasien tidak datang.

### 2. SMS Pengingat Belum Efektif
Pasien yang datang **tanpa** menerima SMS pengingat justru lebih banyak. Ini mengindikasikan perlu evaluasi ulang terhadap sistem pengiriman SMS.

### 3. Distribusi Jadwal Tidak Merata
Hari **Selasa dan Rabu** memiliki beban appointment yang jauh lebih tinggi dibanding hari lain, yang bisa membebani tenaga medis.

## Rekomendasi

- Persingkat jangka waktu antara penjadwalan dan hari pertemuan
- Evaluasi ulang sistem SMS pengingat (waktu kirim, frekuensi, dan isi pesan)
- Ratakan distribusi jadwal appointment agar tidak menumpuk di hari tertentu

## Tech Stack

- **Python 3.13**
- **Pandas** - Data manipulation & analysis
- **Matplotlib** - Data visualization

## Cara Menjalankan

1. Clone repository ini
   ```
   git clone https://github.com/bevankeren/medical-appointment-analysis.git
   ```

2. Install dependencies
   ```
   pip install -r requirements.txt
   ```

3. Download dataset dari [Kaggle](https://www.kaggle.com/datasets/joniarroba/noshowappointments) dan letakkan file `KaggleV2-May-2016.csv` di root folder project

4. Buka notebook
   ```
   jupyter notebook medical_appointment_analysis.ipynb
   ```

## Struktur Project

```
medical-appointment-analysis/
|-- medical_appointment_analysis.ipynb   # Notebook utama
|-- requirements.txt                     # Dependencies
|-- README.md                            # Dokumentasi
|-- .gitignore                           # File yang di-ignore git
```

## Author

**Muhammad Bevan Alqarana**

