# Klasifikasi Fungsi Protein Pohon Ramin dengan ESM-2 dan Multilayer Perceptron

## Daftar Isi

- [Latar Belakang](#latar-belakang)
- [Alur Metode](#alur-metode)
- [Hasil](#hasil)
- [Notebook](#notebook)
- [Cara Menjalankan](#cara-menjalankan)

## Latar Belakang

Ramin (*Gonystylus bancanus*) adalah pohon bernilai komersial tinggi yang terancam punah (CITES Appendix II, IUCN Red List). Sebagian besar proteinnya belum memiliki anotasi fungsi sehingga peran proteinnya sulit dipahami. Penelitian ini mengklasifikasikan fungsi protein Ramin ke dalam *Gene Ontology* (GO) *term* menggunakan *embedding* model bahasa protein ESM-2 dan *Multilayer Perceptron* (MLP) multi-label, lalu memakai model terlatih untuk memprediksi fungsi protein yang belum teranotasi.

## Alur Metode

```mermaid
flowchart LR
    A[Sekuen protein Ramin] --> B["ESM-2 650M<br/>mean pooling<br/>1.280 dimensi"]
    B --> C["MLP multi-label<br/>1280-512-256-1210"]
    C --> D["Sigmoid<br/>+ threshold"]
    D --> E[GO term hasil prediksi]
```

| Komponen | Pengaturan |
|---|---|
| Fitur | *Embedding* `esm2_t33_650M_UR50D`, bobot dibekukan, *mean pooling*, 1.280 dimensi |
| Model | MLP tiga lapisan linear, 1.098.170 parameter, ReLU, *dropout* setelah lapisan tersembunyi pertama |
| *Loss* dan *optimizer* | `BCEWithLogitsLoss`, Adam |
| Pembagian data | *Iterative stratified sampling* dengan penguncian kelas langka: 12.899 data latih dan 3.248 data uji, tanpa kebocoran label |
| Validasi | 15% data latih (1.935 protein) |
| *Hyperparameter* | *Grid Search* 27 kombinasi: *learning rate* 0,001, *batch size* 64, *dropout* 0,2 |
| Pelatihan | Maksimal 100 *epoch*, *early stopping* (*patience* 10), *seed* 42 |
| *Threshold* | Statis 0,4 dan adaptif per kelas (kandidat 0,1 sampai 0,9) |

## Hasil

Evaluasi pada 3.248 protein data uji (1.210 kelas GO):

| Metrik | *Threshold* adaptif | *Threshold* statis 0,4 |
|---|---|---|
| *Subset Accuracy* | 75,86% | 77,74% |
| *Jaccard Similarity* | 83,91% | 84,37% |
| *Hamming Loss* | 0,00038 | 0,00034 |
| *Macro F1-Score* | 45,30% | 45,41% |
| *Micro F1-Score* | 89,05% | 90,00% |

- Model jauh lebih baik pada GO *term* yang sering muncul daripada yang langka (selisih *Micro* dan *Macro F1-Score* sekitar 44 poin).
- *Threshold* adaptif tidak mengungguli *threshold* statis secara keseluruhan.
- Pada inferensi, model memprediksi GO *term* untuk **13.115 dari 22.588** protein tanpa anotasi (58,06%).

## Notebook

Urutan menjalankan: `prepros` → `freeze_train_test` → `seeing` → `model_MLP`.

| Notebook | Fungsi | Colab |
|---|---|---|
| `prepros.ipynb` | Membaca FASTA dan anotasi GO, membersihkan data, binarisasi label, ekstraksi *embedding* ESM-2 | [Buka di Colab](https://colab.research.google.com/github/citrawahyuni2765/klasifikasi-fungsi-protein-ramin/blob/main/prepros.ipynb) |
| `freeze_train_test.ipynb` | Pembagian data latih dan uji dengan *iterative stratified sampling* dan penguncian kelas langka | [Buka di Colab](https://colab.research.google.com/github/citrawahyuni2765/klasifikasi-fungsi-protein-ramin/blob/main/freeze_train_test.ipynb) |
| `seeing.ipynb` | Pemeriksaan data dan terjemahan ID GO menjadi nama fungsi | [Buka di Colab](https://colab.research.google.com/github/citrawahyuni2765/klasifikasi-fungsi-protein-ramin/blob/main/seeing.ipynb) |
| `model_MLP.ipynb` | *Grid Search*, pelatihan, kalibrasi *threshold*, evaluasi, visualisasi PCA, dan inferensi | [Buka di Colab](https://colab.research.google.com/github/citrawahyuni2765/klasifikasi-fungsi-protein-ramin/blob/main/model_MLP.ipynb) |

## Cara Menjalankan

1. Buka notebook di **Google Colab** dengan GPU (dikembangkan pada NVIDIA T4).
2. Siapkan data pada Google Drive dengan struktur berikut, sesuai path di notebook:

   ```
   MyDrive/SKRIPSI_CITRA/
   ├── data/            # berkas FASTA dan anotasi (TSV)
   ├── preprocessing/
   ├── train_test/
   ├── seeing/
   └── model_MLP/
   ```

3. Jalankan notebook sesuai urutan di atas. Pustaka dipasang pada sel awal tiap notebook (`!pip install ...`): PyTorch, Transformers, scikit-learn, scikit-multilearn, goatools, Biopython, pandas, NumPy, matplotlib, seaborn.
