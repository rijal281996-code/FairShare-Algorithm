# FairShare-Algorithm
## FairShare — Penjelasan Arsitektur

### Cara Menjalankan
```bash
python3 fairshare.py
```

---

### Alur Logika

Program berjalan dalam 3 langkah input → 1 langkah kalkulasi → 2 output:

**Input:**
1. Jumlah penghuni `N`
2. Per penghuni: nama, total daya perangkat (Watt), jam pakai per hari
3. Total tagihan bulanan (Rupiah)

**Kalkulasi inti:**
```
kWh_penghuni   = Watt × Jam / 1000
proporsi       = kWh_penghuni / total_kWh_semua
tagihan_bayar  = proporsi × total_tagihan
```
Logikanya: kWh dipakai sebagai *proxy* konsumsi energi relatif. Penghuni yang menyalakan AC 8 jam sehari otomatis menanggung porsi lebih besar dibanding yang cuma pakai kipas 4 jam.

**Output:** tabel detail + ringkasan siap disalin ke grup WhatsApp.

---

### 2 Edge Cases & Cara Penanganannya

| # | Edge Case | Skenario | Penanganan |
|---|---|---|---|
| **A** | **Input non-numerik** | User mengetik `"dua ratus"` atau `"--"` saat diminta angka | `try/except ValueError` di fungsi `input_float()` & `input_int()` — program menampilkan pesan error lalu meminta input ulang tanpa crash |
| **B** | **Seluruh konsumsi = 0** | Semua penghuni input 0 Watt atau 0 jam (pembagi `total_kWh` jadi nol → `ZeroDivisionError`) | Dicek sebelum pembagian: jika `total_kwh == 0`, tagihan dibagi **rata** dan peringatan ditampilkan — tidak ada pembagian dengan nol |

Ada juga bonus guard: jam pemakaian > 24 jam otomatis di-clamp ke 24, dan selisih pembulatan Rupiah dilaporkan secara transparan.
