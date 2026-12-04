# bertopic-ulasan-akomodasi-bali

# Pemodelan Topik Ulasan Wisatawan pada Akomodasi di Bali Menggunakan BERTopic untuk Mengidentifikasi Aspek Utama Hospitalitas

## Deskripsi Penelitian

Penelitian ini bertujuan untuk melakukan pemodelan topik terhadap ulasan wisatawan pada akomodasi di Bali menggunakan metode BERTopic. Pemodelan dilakukan untuk mengidentifikasi topik-topik yang muncul dalam ulasan wisatawan serta mengetahui aspek-aspek utama hospitalitas yang dibahas oleh wisatawan.

Penelitian menggunakan dataset Bali Hotel Reviews Dataset Version 2 yang diperoleh dari Mendeley Data. Data ulasan berasal dari Tripadvisor dan diproses melalui beberapa tahapan sebelum digunakan dalam pemodelan BERTopic.

## Tujuan Penelitian

1. Melakukan preprocessing terhadap data ulasan wisatawan pada akomodasi di Bali.
2. Menerapkan metode BERTopic untuk mengelompokkan ulasan berdasarkan kesamaan topik.
3. Mengidentifikasi dan menganalisis aspek utama hospitalitas berdasarkan hasil pemodelan topik.

## Dataset Information

- **Dataset:** Bali Hotel Reviews Dataset Version 2
- **Source:** Mendeley Data
- **Original Source of Reviews:** Tripadvisor
- **License:** Creative Commons Attribution 4.0 International (CC BY 4.0)
- **License URL:** https://creativecommons.org/licenses/by/4.0/
- **Modification:** Dataset digunakan sebagai data mentah dan diproses lebih lanjut untuk penelitian.
- **Public Dataset File:** `Raw/Bali_Hotel_Review_Public.csv`
- **Privacy:** Kolom `UserID` tidak disertakan dalam salinan dataset yang dipublikasikan di repository ini.

## Struktur Repository

```text
bertopic-ulasan-akomodasi-bali/
│
├── Raw/
│   └── Bali_Hotel_Review_Public.csv
│
├── Process/
│   ├── bali_hotel_reviews_preprocessed.csv
│   ├── bertopic_topic_information.csv
│   └── bertopic_document_topic_results.csv
│
├── Notebook/
│   ├── 02_preprocessing_bali_hotel_reviews.ipynb
│   └── 03_bertopic_modeling_bali_hotel_reviews.ipynb
│
├── Reference/
│   └── File referensi penelitian (.pdf)
│
├── Readme/
│
├── Proposal/
│   └── Draft_Proposal_BAB_III_Scholastika.pdf
│
└── README.md
```

## Proposal Penelitian

Folder `Proposal` digunakan untuk menyimpan dokumen proposal penelitian yang berkaitan dengan proses penyusunan tugas akhir.

Dokumen yang tersedia:

- `Draft_Proposal_BAB_III_Scholastika.pdf`: Draft BAB III yang berisi metodologi penelitian dan perancangan tahapan penelitian.

## Metodologi Penelitian

Penelitian ini menggunakan metode BERTopic untuk melakukan pemodelan topik terhadap ulasan wisatawan. Tahapan pengolahan data meliputi:

1. Pengumpulan dataset ulasan wisatawan.
2. Pemeriksaan dan pemahaman karakteristik dataset.
3. Preprocessing teks ulasan.
4. Pembentukan representasi teks menggunakan Sentence Transformer.
5. Reduksi dimensi menggunakan UMAP.
6. Pengelompokan dokumen menggunakan HDBSCAN.
7. Pembentukan representasi topik menggunakan BERTopic.
8. Evaluasi hasil pemodelan dan interpretasi topik.

## Teknologi dan Library

Penelitian ini menggunakan beberapa teknologi dan library berikut:

- Python
- Google Colab
- Pandas
- NumPy
- Sentence Transformers
- UMAP
- HDBSCAN
- BERTopic
- Gensim
- Scikit-learn
- Matplotlib

## Notebook Penelitian

| Notebook | Keterangan |
|---|---|
| `02_preprocessing_bali_hotel_reviews.ipynb` | Tahapan preprocessing dan persiapan dataset. |
| `03_bertopic_modeling_bali_hotel_reviews.ipynb` | Penerapan BERTopic, analisis topik, dan evaluasi hasil pemodelan. |

## Hasil Pemodelan

Hasil pemodelan BERTopic direncanakan disimpan dalam folder `Process`, yang terdiri dari:

- `bertopic_topic_information.csv`: Informasi topik, jumlah dokumen, dan representasi kata setiap topik.
- `bertopic_document_topic_results.csv`: Hasil pengelompokan setiap ulasan ke dalam topik.

Evaluasi pemodelan mencakup Topic Coherence (C_V), Topic Diversity, dan persentase outlier.

## Referensi

Referensi penelitian yang digunakan dalam penyusunan penelitian ini disimpan dalam folder `Reference`.

## Pengelolaan Repository

Repository ini digunakan untuk mendokumentasikan dan mengelola seluruh tahapan penelitian, mulai dari penyimpanan dataset mentah, preprocessing, pemodelan BERTopic, dokumentasi hasil penelitian, hingga penyimpanan referensi dan proposal.

---

**Catatan:** Repository ini dikembangkan sebagai bagian dari kegiatan penelitian tugas akhir pada Program Studi Teknik Informatika Pariwisata, Institut Bisnis dan Teknologi Indonesia (INSTIKI).
