# Panduan Penggunaan Repository

## 1. Deskripsi

Repository ini berisi dokumentasi, dataset, notebook, referensi, dan dokumen pendukung penelitian berjudul:

**Pemodelan Topik Ulasan Wisatawan pada Akomodasi di Bali Menggunakan BERTopic untuk Mengidentifikasi Aspek Utama Hospitalitas.**

Repository ini dikembangkan untuk mendokumentasikan dan mengelola tahapan penelitian, mulai dari persiapan dataset, preprocessing, pemodelan topik menggunakan BERTopic, hingga analisis dan evaluasi hasil penelitian.

## 2. Struktur Folder

- **Raw:** Menyimpan dataset ulasan wisatawan sebelum preprocessing. Dataset yang tersedia merupakan salinan data tanpa kolom `UserID`.
- **Process:** Menyimpan dataset hasil preprocessing dan hasil pemodelan BERTopic.
- **Notebook:** Menyimpan notebook Python yang digunakan untuk preprocessing dan pemodelan BERTopic.
- **Reference:** Menyimpan jurnal dan dokumen referensi penelitian.
- **Readme:** Menyimpan panduan penggunaan dan informasi tautan dokumen.
- **Proposal:** Menyimpan dokumen proposal penelitian, termasuk draft BAB III.

## 3. Cara Penggunaan

1. Unduh atau clone repository ini ke komputer.
2. Buka folder `Proposal` untuk mengakses dokumen proposal penelitian.
3. Buka folder `Notebook` untuk mengakses notebook penelitian.
4. Jalankan notebook preprocessing untuk memahami tahapan pengolahan data.
5. Pastikan file dataset hasil preprocessing tersedia di folder `Process`.
6. Jalankan notebook pemodelan BERTopic menggunakan dataset hasil preprocessing.
7. Hasil pemodelan dapat dilihat melalui file CSV yang tersedia di folder `Process`.

**Catatan:** Notebook dan file hasil pemodelan digunakan sesuai dengan ketersediaan file pada repository.

## 4. Tautan Dokumen dan Dataset

- **Dataset Mendeley Data:** https://data.mendeley.com/datasets/s62ycm698z/2
- **Notebook Preprocessing:** https://github.com/scholastika-dev/bertopic-ulasan-akomodasi-bali/blob/main/Notebook/02_preprocessing_bali_hotel_reviews.ipynb
- **Notebook BERTopic:** https://github.com/scholastika-dev/bertopic-ulasan-akomodasi-bali/blob/main/Notebook/03_bertopic_modeling_bali_hotel_reviews.ipynb
- **Repository GitHub:** https://github.com/scholastika-dev/bertopic-ulasan-akomodasi-bali
- **Dokumen Draft BAB III:** Tersimpan di folder `Proposal`.

## 5. Informasi Dataset dan Lisensi

- **Dataset:** Bali Hotel Reviews Dataset Version 2
- **Source:** Mendeley Data
- **Original Source of Reviews:** Tripadvisor
- **License:** Creative Commons Attribution 4.0 International (CC BY 4.0)
- **License URL:** https://creativecommons.org/licenses/by/4.0/
- **Modification:** Dataset digunakan sebagai data mentah dan diproses lebih lanjut untuk penelitian.
- **Public Dataset File:** `Raw/Bali_Hotel_Review_Public.csv`
- **Privacy:** Kolom `UserID` tidak disertakan dalam salinan dataset yang dipublikasikan di repository ini.

---

Repository ini
