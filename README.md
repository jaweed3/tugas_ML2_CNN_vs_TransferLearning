# CNN vs Transfer Learning untuk Klasifikasi Citra

**Mata Kuliah:** Pengolahan Citra / Deep Learning  
**Topik:** Perbandingan CNN from scratch dan Transfer Learning (VGG16)  
**Nama:** Fatih Jawwad Al Mumtaz  
**NIM:** 452024611047  
**Dosen:** Oddy Virgantara Putra

## Deskripsi

Eksperimen ini membandingkan dua pendekatan klasifikasi citra biner (cat vs dog):
1. **CNN from scratch** pada dataset **CIFAR-10** (2 kelas: cat, dog)
2. **Transfer learning** menggunakan **VGG16** pada dataset **Cats vs Dogs** dari TensorFlow Datasets

Dua strategi transfer learning diterapkan: feature extraction dan fine-tuning.

## Struktur Folder

```
project-cnn-vs-transfer-learning/
├── notebook/
│   └── cnn_vs_transfer_learning.ipynb
├── report/
│   └── laporan.pdf
├── images/
│   └── (plots hasil eksperimen)
├── README.md
├── requirements.txt
└── generate_notebook.py
```

## Library yang Digunakan

| Library | Versi | Kegunaan |
|---------|-------|----------|
| tensorflow | >=2.10 | Framework deep learning |
| tensorflow-datasets | >=4.8 | Dataset Cats vs Dogs |
| numpy | >=1.21 | Operasi numerik |
| matplotlib | >=3.4 | Visualisasi |
| scikit-learn | >=1.0 | Evaluasi (confusion matrix, classification report) |
| seaborn | >=0.11 | Visualisasi confusion matrix |

## Cara Menjalankan

```bash
# Install dependencies
pip install -r requirements.txt
# atau pake uv
uv pip install -r requirements.txt

# Jalankan notebook
jupyter notebook notebook/cnn_vs_transfer_learning.ipynb
```

## Dataset

1. **CIFAR-10 (cat vs dog):** 5000 training + 1000 test per kelas, ukuran 32x32
2. **Cats vs Dogs:** 1000 gambar per kelas dari TensorFlow Datasets, resize ke 150x150

Keduanya balanced (50:50) dan di-split 70-15-15.

## Hasil Ringkasan

| Metrik | CNN Scratch | Transfer Learning |
|--------|-------------|-------------------|
| Test Accuracy | ~72% | ~89% |
| Parameter | ~150K | ~14.7M |
| Input Size | 32x32 | 150x150 |

## Kontak

- **GitHub:** [jaweed3](https://github.com/jaweed3/tugas_ML2_CNN_vs_TransferLearning)
