# Analisis Pola Leksikal dan Struktural dalam Membedakan Judul Berita Clickbait dan Non-Clickbait Berbahasa Indonesia

## Ringkasan Proyek

Proyek ini melakukan eksperimen komparatif untuk menganalisis apakah judul berita _clickbait_ berbahasa Indonesia lebih dibedakan oleh **pilihan kata (fitur leksikal)** atau oleh **bentuk penulisannya (fitur struktural)**, serta menguji apakah penggabungan keduanya memberikan performa yang lebih baik. Algoritma klasifikasi (_Multinomial Naive Bayes_, _Logistic Regression_, dan _LinearSVC_) digunakan sebagai instrumen analisis komparatif dengan **Macro F1-score** sebagai metrik evaluasi utama.

## Dataset

- **Sumber:** CLICK-ID (William & Sari, 2020) melalui [Mendeley Data](https://data.mendeley.com/datasets/k42j7x2kpn/1)
- **Subset:** `main` (15.000 judul berita berlabel dari 12 penerbit daring Indonesia)
- **Hasil Audit Kualitas Data:** 14.968 judul valid (menghapus 19 baris konflik label dari 8 judul identik dan 13 baris duplikat konsisten)
- **Distribusi Kelas Akhir:** 8.689 _non-clickbait_ (58,05%) dan 6.279 _clickbait_ (41,95%)
- **Pembagian Data:** 80% data latih (11.974 judul) dan 20% data uji (2.994 judul) secara _stratified_ (`random_state=42`)

## Struktur Repositori

```text
.
├── click.ipynb                                      # Notebook utama seluruh eksperimen (Bagian 1-8)
├── main.csv                                         # Dataset CLICK-ID subset main
├── model/
│   └── best_clickbait_pipeline_e6_linearsvc.joblib  # Bundle pipeline terbaik (TF-IDF, Scaler, LinearSVC)
└── README.md
```
