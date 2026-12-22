# Praktikum Deep Learning untuk Data Gambar: Klasifikasi dengan CNN

Notebook praktikum **Implementasi AI, Pertemuan 13**. *Convolutional Neural Network* (CNN) mengenali angka 0–9 dari gambar tulisan tangan MNIST berukuran 28 × 28 piksel, lalu dibandingkan dengan k-NN dari Pertemuan 12 pada data yang sama. Percobaan awal sengaja menghasilkan akurasi yang kurang bagus, lalu Anda memperbaikinya melalui tiga eksperimen. Eksperimen terakhir memakai Fashion-MNIST.

## Isi Repo

| File | Keterangan |
|---|---|
| `Praktikum_DL_Klasifikasi_Gambar_CNN_M13.ipynb` | Notebook praktikum: dataset, pra-pemrosesan, konsep CNN, pelatihan, evaluasi, pembanding k-NN, prediksi, dan tiga eksperimen |
| `README.md` | Petunjuk ini |

## Langkah Pengerjaan

1. **Fork repo ini.** Klik tombol **Fork** di kanan atas, lalu **Create fork**. Repo salinan akan muncul di akun GitHub Anda, misalnya `github.com/<username-anda>/praktikum-dl-gambar`.
2. **Buka notebook dari fork Anda.** Di repo fork, klik file `Praktikum_DL_Klasifikasi_Gambar_CNN_M13.ipynb`, lalu salin alamatnya dari address bar.
3. **Buka di Google Colab.** Pilih **File → Open notebook → GitHub**, tempel alamat tadi, lalu tekan **Enter**. Pastikan alamat yang terbuka memuat username Anda, bukan `sandysr-ug`.
4. **Jalankan seluruh sel:** **Runtime → Run all**. Jika muncul peringatan bahwa notebook ini bukan buatan Google, pilih **Run anyway**. Runtime CPU sudah cukup; GPU hanya mempercepat eksperimen dengan data penuh.
5. **Simpan ke fork Anda.** Klik tautan **Save in GitHub to keep changes** di samping judul notebook, tulis pesan commit, misalnya `percobaan awal`, lalu klik **OK**. Setelah itu, cek halaman **Commits** di fork Anda.
6. **Kerjakan tiga eksperimen** di bagian 11 notebook. Setiap selesai satu eksperimen, simpan lagi dengan pesan commit yang jelas, misalnya `eksperimen 1: epoch 5`.

> **Ingat:**
> - Ctrl+S hanya menyimpan ke Google Drive, bukan ke GitHub.
> - Biarkan fork Anda **Public** agar dosen dapat membukanya.
> - Hasil Deep Learning bisa sedikit berbeda antara CPU dan GPU (biasanya kurang dari 1%). Hal ini wajar.

## Dataset

- **MNIST**: 70.000 gambar angka tulisan tangan 28 × 28 piksel (60.000 latih, 10.000 uji), 10 kelas.
- **Fashion-MNIST** (Zalando Research): 70.000 gambar pakaian 28 × 28 piksel dengan pembagian yang sama, 10 kelas.

Keduanya dimuat lewat `tensorflow.keras.datasets` dan diunduh otomatis saat notebook dijalankan. Tidak perlu mengunggah file.

## Kebutuhan

Google Colab dengan pustaka bawaan: `tensorflow`, `numpy`, `pandas`, `matplotlib`, dan `scikit-learn`. Percobaan awal selesai dalam beberapa detik; eksperimen dengan 60.000 gambar memerlukan beberapa menit dengan CPU.
