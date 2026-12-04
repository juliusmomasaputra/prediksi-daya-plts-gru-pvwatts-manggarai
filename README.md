# Prediksi Daya Listrik Harian PLTS Satu Hari ke Depan Menggunakan GRU dan Model PVWatts Berbasis Data NASA POWER di Kabupaten Manggarai

Proposal penelitian (seminar proposal) program studi TI-MTI, INSTIKI.

* Penulis: Yulius Moma Saputra
* Dosen pembimbing 1: Bapak I Gede Totok Suryawan,S.Kom.,M.T.
* Status: **proposal dan prototipe awal**. Hasil di folder `Notebook/hasil` adalah hasil percobaan awal dan belum di-tuning.

## Ringkasan

Radiasi matahari harian satu hari ke depan (t+1) diprediksi dengan **GRU** dari data NASA POWER titik -8,61 LS dan 120,46 BT (sekitar Ruteng, Kabupaten Manggarai) periode 2015 sampai 2025 (4.018 hari). Pembandingnya adalah **Random Forest** dan **persistence** (besok sama dengan hari ini). Radiasi hasil prediksi lalu diubah menjadi daya listrik PLTS per 1 kWp dengan model **PVWatts**, dan rumus performance ratio (PR 0,8) dipakai sebagai pembanding. Penelitian ini juga mengukur seberapa besar galat prediksi radiasi memengaruhi galat daya.

## Struktur folder

|Folder|Isi|
|-|-|
|`Raw/`|Data mentah NASA POWER sebelum pra-pemrosesan (tidak diubah)|
|`Process/`|Data hasil pra-pemrosesan: `data\\\\\\\\\\\\\\\_proses\\\\\\\\\\\\\\\_harian.csv` (fitur terpilih, fitur bulan, pembagian latih/validasi/uji) dan `data\\\\\\\\\\\\\\\_ternormalisasi.csv` (min-max dari data latih)|
|`Notebook/`|Model dan sistem: `prototipe\\\\\\\\\\\\\\\_gru\\\\\\\\\\\\\\\_pvwatts\\\\\\\\\\\\\\\_colab.ipynb`; hasil percobaan di `Notebook/hasil/`|
|`Reference/`|Daftar paper penelitian terdahulu: `daftar\\\\\\\\\\\\\\\_referensi.md`|
|`README.md`|Dokumen ini|

## Cara menggunakan

1. Buka notebook di Google Colab: https://colab.research.google.com/github/USERNAME/NAMA-REPO/blob/main/Notebook/prototipe\_gru\_pvwatts\_colab.ipynb (ganti `USERNAME` dan `NAMA-REPO`; berlaku untuk repositori publik). Atau unduh notebook lalu *Upload notebook* di colab.research.google.com.
2. Jalankan sel dari atas ke bawah.
3. Di sel 2, unggah berkas dari `Raw/` (`POWER\\\\\\\\\\\\\\\_Point\\\\\\\\\\\\\\\_Daily\\\\\\\\\\\\\\\_20150101\\\\\\\\\\\\\\\_20251231\\\\\\\\\\\\\\\_008d61S\\\\\\\\\\\\\\\_120d46E\\\\\\\\\\\\\\\_LST.csv`).
4. Tunggu pelatihan GRU selesai (sekitar 3 sampai 10 menit di CPU). Tidak perlu GPU.
5. Hasil diunduh sebagai `hasil\\\\\\\\\\\\\\\_prototipe.zip`.

## Alur data

`Raw` (CSV NASA POWER) -> pra-pemrosesan (fitur radiasi, suhu maksimum, kelembapan, tutupan awan, curah hujan, bulan sin dan cos; pembagian 70/15/15 menurut waktu; normalisasi min-max dari data latih) -> `Process` -> GRU, Random Forest, persistence -> radiasi t+1 -> PVWatts -> daya.

## Hasil awal (data uji 604 hari terakhir, prototipe)

|Model|RMSE (kWh/m²/hari)|MAE|R²|
|-|-|-|-|
|GRU (rata-rata 3 seed)|0,743|0,541|0,502|
|Random Forest|0,755|0,540|0,485|
|Persistence|0,851|0,606|0,347|

Daya AC puncak per 1 kWp (rata-rata 2015 sampai 2025): PVWatts 0,535 kW dan rumus PR 0,591 kW.

## Keterbatasan

* Satu titik NASA POWER mewakili satu kabupaten; data berbasis satelit dan reanalisis, bukan pengukuran langsung.
* Daya dihitung pada kondisi puncak harian dengan profil iradians yang diasumsikan, bukan data per jam.
* GRU hanya sedikit lebih baik daripada Random Forest dan belum diuji signifikansinya.
* Parameter PVWatts (koefisien suhu -0,47 %/°C, rugi sistem 14%, efisiensi inverter 96%) sesuai manual NREL (Dobos, 2014), tetapi suhu sel dihitung dengan model Sandia (King dkk., 2004), bukan model suhu bawaan PVWatts.

## Dokumen

* Proposal: https://docs.google.com/document/d/1LqyDgQqiEjeF-3qWA-hqDljFW2ABA-NNBX81nYSMfdU/edit?usp=sharing

## Sumber data

NASA POWER (Prediction of Worldwide Energy Resources), https://power.larc.nasa.gov. Data harian CERES SYN1deg dan MERRA-2, diunduh oleh penulis.

