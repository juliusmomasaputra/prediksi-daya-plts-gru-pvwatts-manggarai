# Data hasil pra-pemrosesan

Dibuat dari `Raw/POWER_Point_Daily_20150101_20251231_008d61S_120d46E_LST.csv`.

| Berkas | Isi |
|---|---|
| `data_proses_harian.csv` | 4.018 hari. Kolom: radiasi (`ALLSKY_SFC_SW_DWN`, kWh/m²/hari), suhu maksimum (`T2M_MAX`, °C), kelembapan relatif (`RH2M`, %), tutupan awan (`CLOUD_AMT`, %), curah hujan (`PRECTOTCORR`, mm/hari), `bulan_sin`, `bulan_cos`, angin 2 m (`WS2M`, m/s, dipakai untuk suhu sel PVWatts), dan `bagian` (latih, validasi, uji). |
| `data_ternormalisasi.csv` | Fitur model GRU dan Random Forest setelah normalisasi min-max. Nilai minimum dan maksimum dihitung **hanya dari data latih** (2.812 hari pertama) agar tidak terjadi kebocoran data. |

Langkah pra-pemrosesan:

1. Nilai -999 dianggap data kosong. Hasil pemeriksaan: tidak ada data kosong pada kolom yang dipakai.
2. Fitur terpilih: radiasi, suhu maksimum, kelembapan, tutupan awan, curah hujan. `ALLSKY_KT` dan `CLRSKY_SFC_SW_DWN` tidak dipakai karena diturunkan dari radiasi itu sendiri (kebocoran data).
3. Fitur bulan: sin(2π × bulan / 12) dan cos(2π × bulan / 12).
4. Pembagian menurut waktu: 70% latih (2015-01-01 sampai 2022-09-12), 15% validasi (602 hari), 15% uji (604 hari, sampai 2025-12-31).
5. Normalisasi min-max dari data latih.

Catatan: jendela 7 hari dibentuk di dalam notebook (sel 4), bukan di berkas ini.
