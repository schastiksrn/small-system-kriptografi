# Log Audit Keuangan Berbasis Kriptografi

Proyek UAS mata kuliah **Keamanan dan Integritas Data**, Semester Gasal 2026/2027.

Sistem kecil untuk mencatat transaksi simpan-pinjam koperasi mahasiswa sedemikian rupa sehingga auditor eksternal dapat membuktikan bahwa tidak ada baris yang diubah, dihapus, disisipkan, atau ditukar urutannya — dan bahwa log benar-benar diterbitkan oleh bendahara resmi.

## Kelompok 9

| Nama | NIM |
| --- | --- |
| Scholastika Andriani Seran | 2501554110 |
| Nasywa Callula Azzah Darmawan | 2501554235 |
| Taqrifan Wicaksono | 2501554165 |

## Ringkasan sistem

Setiap entri log ditautkan ke entri sebelumnya, diberi tag HMAC, lalu dikelompokkan per batch. Root Merkle tiap batch ditandatangani dengan kunci privat bendahara.

| Lapisan | Primitif | Kunci | Yang dijaga |
| --- | --- | --- | --- |
| 1 | SHA-256 hash chain | tidak ada | integritas isi dan urutan |
| 2 | HMAC-SHA256 per entri | simetris | integritas + autentikasi pihak yang berbagi kunci |
| 3 | Merkle tree per batch | tidak ada | integritas + bukti per baris |
| 4 | RSA-PSS pada root checkpoint | asimetris | autentikasi + nirsangkal |

Verifikator hanya memegang public key, sehingga auditor eksternal tidak perlu memegang rahasia apa pun.

## Konfigurasi

| Parameter | Nilai | Alasan |
| --- | --- | --- |
| `seed` | `9510` | 9 × 1000 + 510, unik per nomor kelompok |
| `n_entri` | `17483` | bukan kelipatan `ukuran_batch`, sehingga batch terakhir parsial (624 entri) ikut teruji |
| `ukuran_batch` | `733` | bukan pangkat dua, sehingga aturan daun ganjil benar-benar terpicu di beberapa tingkat pohon |
| `algoritma_ttd` | `rsa-pss` (2048 bit) | tanda tangan 256 byte, overhead terlihat jelas di tabel |
| `n_ukur_verifikasi` | `[1000, 10000]` | titik ukur waktu verifikasi |
| `mode_uji_cepat` | `False` | eksperimen akhir |

`konfig_id` = `39350735` (SHA-256 dari KONFIG, 8 heksadesimal pertama).

## Struktur berkas

```
.
├── Proyek KID 2026 - Audit log.ipynb   # notebook utama
├── grafik1_deteksi.png                 # matriks deteksi serangan
├── grafik2_waktu.png                   # verifikasi penuh vs bukti satu entri
└── konfig_kelompok.json                # konfigurasi + identitas kelompok
```

## Cara menjalankan

```bash
pip install cryptography pandas matplotlib
jupyter notebook "Proyek KID 2026 - Audit log.ipynb"
```

Jalankan **Run All**. Seluruh proses selesai di bawah satu menit dan menghasilkan kedua grafik serta `konfig_kelompok.json`.

## Keputusan desain

**Serialisasi.** Hanya `id`, `timestamp`, dan `data` yang diserialisasi, memakai `json.dumps(..., sort_keys=True, separators=(",", ":"))`. `prev_hash`, `hash`, dan `hmac` tidak ikut karena identitas isi entri harus independen dari posisinya. Format kanonik ini menjamin dua entri berisi sama menghasilkan byte sama.

**Penautan hash.** `SHA-256(serialisasi(isi) ‖ prev_hash)`, dengan `prev_hash` diubah dari heksadesimal menjadi 32 byte mentah. Karena JSON bersifat self-terminating, tidak ada ambiguitas batas antar-field saat penggabungan.

**HMAC.** Menutup byte yang sama persis dengan `hash_entri`, memakai kunci turunan `SHA-256("hmac-<seed>")`. Konsekuensinya, bila `hash` lolos tetapi `hmac` gagal, penyebabnya pasti kunci — bukan isi entri.

**Daun ganjil.** Daun terakhir digandakan. Konvensi ini wajib sama dengan yang dipakai `bukti_merkle()`; kalau berbeda, root tidak akan cocok dengan bukti.

**Lokalisasi.** `verifikasi_rantai` menelusuri log dengan `prev` dimulai dari nol, mencatat **semua** indeks yang gagal, lalu melanjutkan dengan hash yang tercatat di entri. Dengan begitu satu kerusakan tidak menandai seluruh entri sesudahnya.

## Hasil

### Matriks deteksi

| Serangan | V-hash | V-hmac | V-ttd |
| --- | --- | --- | --- |
| A1 ubah nilai | terdeteksi | terdeteksi | terdeteksi |
| A2 hapus | terdeteksi | terdeteksi | terdeteksi |
| A3 sisip | terdeteksi | terdeteksi | terdeteksi |
| A4 tukar | terdeteksi | terdeteksi | terdeteksi |
| A5 recompute tanpa kunci | **LOLOS** | terdeteksi | terdeteksi |
| A6 recompute + kunci HMAC | **LOLOS** | **LOLOS** | terdeteksi |
| A7 truncation | **LOLOS** | **LOLOS** | terdeteksi |

### Akurasi lokalisasi (V-hash)

| Serangan | Indeks sasaran | Dilaporkan | Tepat (±1) |
| --- | --- | --- | --- |
| A1 ubah nilai | 8741 | `[8741]` | ya |
| A2 hapus | 8741 | `[8741]` | ya |
| A3 sisip | 8741 | `[8741, 8742]` | ya |
| A4 tukar | 8741 | `[8741, 8742, 8743]` | ya |

### Waktu verifikasi

| n | verifikasi penuh | bukti satu entri | rasio |
| --- | --- | --- | --- |
| 1.000 | 24,0 ms | 2,26 ms | 10,6× |
| 10.000 | 224,4 ms | 2,30 ms | 97,4× |

Waktu absolut bergantung pada beban mesin dan bisa berubah sekitar dua kali antar pengukuran. Yang bermakna adalah **bentuk kurvanya**: verifikasi penuh tumbuh linear terhadap n, sedangkan bukti Merkle datar karena panjangnya hanya bergantung pada ukuran batch (log₂ 733 ≈ 10 hash).

### Overhead penyimpanan

| Komponen | Byte total | Byte per entri |
| --- | --- | --- |
| hash rantai | 559.456 | 32,00 |
| prev_hash | 559.456 | 32,00 |
| HMAC | 559.456 | 32,00 |
| tanda tangan checkpoint | 6.144 | 0,35 |

## Temuan utama

1. **Hash chain saja tidak cukup.** Pada A5 penyerang menghitung ulang seluruh rantai dari titik sasaran tanpa memegang kunci apa pun, dan V-hash meloloskan log palsu. Yang tidak dapat ia hitung ulang adalah `hmac` dan root checkpoint yang bertanda tangan.
2. **HMAC hanya melindungi selama kuncinya rahasia.** Pada A6 kunci HMAC bocor, sehingga V-hmac ikut lolos. Satu-satunya yang bertahan adalah tanda tangan asimetris, karena penyerang tetap tidak memegang private key.
3. **Truncation hanya terdeteksi oleh checkpoint.** Memotong ekor log tidak merusak rantai hash mana pun. Yang menangkapnya adalah tanda tangan atas `jumlah` entri per batch, yang membuat total entri pada checkpoint tidak lagi cocok dengan panjang log.

## Batasan

- Kunci HMAC diturunkan dari `seed` yang tertulis di notebook. Ini memudahkan reproduksi, tetapi **tidak layak untuk produksi** — kunci harus dibangkitkan acak dan disimpan di luar kode.
- Private key hanya hidup di memori selama notebook berjalan. Tidak ada mekanisme rotasi, pencabutan, maupun penyimpanan aman.
- Verifikasi penuh bersifat O(n) dan memeriksa ulang seluruh log; untuk log yang sangat besar perlu strategi inkremental.
- Data uji seluruhnya sintetis, dibangkitkan dengan `random.Random(seed)`.

## Referensi

Panduan Project Keamanan dan Integritas Data, Semester Gasal 2026/2027.
