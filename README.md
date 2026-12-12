# Implementasi Transformasi-Z dan Transformasi-Z Invers pada Sinyal Akselerometer

Proyek ini menganalisis sinyal akselerometer 3 sumbu (X, Y, Z) untuk aktivitas **Walking** dan **Standing** menggunakan Transformasi-Z pada lingkaran satuan, lalu merekonstruksi sinyal dengan Transformasi-Z invers (integral kontur numerik).

## Isi Repository

| File | Keterangan |
|---|---|
| `KODE_PROGRAM_PROJEK_PSD.ipynb` | Kode program utama |
| `README.md` | Petunjuk menjalankan program |

## Kebutuhan

- Akun Google untuk membuka [Google Colab](https://colab.research.google.com/)
- Library: `numpy`, `pandas`, `matplotlib` (sudah tersedia di Colab, tidak perlu instalasi)
- Dataset dalam format `.zip`

> Program ini dibuat untuk **Google Colab** karena memakai `google.colab.files` untuk mengunggah dataset. Jika dijalankan di Jupyter lokal tanpa diubah, program akan error pada bagian import.

## Dataset

Dataset: [Smartphone-Based Recognition of Human Activities and Postural Transitions](https://archive.ics.uci.edu/dataset/341) (UCI Machine Learning Repository).

Unduh dataset dalam bentuk ZIP. Di dalamnya harus terdapat:

```
RawData/
├── labels.txt
├── acc_exp01_user01.txt
├── acc_exp02_user01.txt
└── ...
```

## Cara Menjalankan

1. Unduh file `KODE_PROGRAM_PROJEK_PSD.ipynb` dari repository ini.
2. Buka [Google Colab](https://colab.research.google.com/), pilih **File > Upload notebook**, lalu pilih file tersebut.
3. Klik **Runtime > Run all**.
4. Saat tombol **Choose Files** muncul di bagian 2, pilih file ZIP dataset.
5. Tunggu sampai unggahan selesai. Sel berikutnya akan berjalan otomatis.

## Alur Program

1. Import library
2. Upload dan ekstrak dataset
3. Mencari file label dan akselerometer
4. Memilih segmen Walking (label `1`) dan Standing (label `5`) dari eksperimen dan pengguna yang sama
5. Menghitung statistik deskriptif (mean, standar deviasi, minimum, maksimum, range, RMS)
6. Menampilkan grafik sinyal pada domain waktu
7. Menghitung Transformasi-Z pada lingkaran satuan (grafik magnitudo dan fase)
8. Merekonstruksi sinyal dengan Transformasi-Z invers
9. Membandingkan sinyal asli dan hasil rekonstruksi
10. Mengevaluasi error (MSE, MAE, error maksimum)
11. Menguji pengaruh jumlah titik kontur
12. Membandingkan karakteristik Walking dan Standing
13. Menampilkan ringkasan hasil

## Hasil yang Diharapkan

- Pasangan eksperimen dan pengguna terpilih: `(1, 1)`
- Jumlah sampel tiap aktivitas: `256`
- MSE rekonstruksi sangat kecil (orde `1e-28`), sehingga sinyal hasil invers praktis sama dengan sinyal asli. Angka persisnya dapat sedikit berbeda di komputer lain.

## Kendala Umum

| Pesan error | Solusi |
|---|---|
| `No module named 'google.colab'` | Jalankan program di Google Colab |
| `Tidak ditemukan file ZIP` | Unggah dataset dalam format `.zip`, bukan folder atau `.rar` |
| `labels.txt tidak ditemukan` | Pastikan ZIP berisi folder `RawData` beserta `labels.txt` |
| Variabel belum terdefinisi (`NameError`) | Jalankan ulang dari awal dengan **Runtime > Run all** |
