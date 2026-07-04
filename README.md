# 👁️ RetinaCheck — Diabetic Retinopathy Detection

> RetinaCheck adalah sistem aplikasi berbasis web yang memanfaatkan teknologi *Deep Learning* dengan arsitektur *pre-trained model* **EfficientNetB4** untuk mendeteksi tingkat keparahan Retinopati Diabetik (*Diabetic Retinopathy*) berbasis citra retina pasien yang diambil menggunakan lensa fundus. 

> Aplikasi ini dirancang guna membantu dokter dan tenaga kesehatan melakukan skrining awal dalam rangka meningkatkan angka deteksi dini retinopati diabetik serta menekan angka gangguan penglihatan dan kebutaan akibat diabetes.

> Klik untuk memulai deteksi: [RetinaCheck](https://retinacheck-dr-detection-secugm11.streamlit.app/)

---

## 📋 Project Overview

| Attribute        | Details                               |
|------------------|---------------------------------------|
| **Author**       | Cheisa Billy Putra Antoni             |
|                  | Muthia Az Zahra                       |
|                  | Farah Maulidya Ariesta                |
| **Date**         | July 4, 2026                          |
| **Type**         | Transfer Learning — Pre-Trainel Model |
| **Goal**         | Diabetic Retinopathy Detection        |
| **Architecture** | EfficientNetB4                        |
| **Language**     | Python 3.11.9                         |

---

## 📁 Project Structure

```
diabetic-retinopathy-detection/
│
├── .streamlit/
│   └── config.toml
│
├── models/
│   └──                           # .h5 model
│
├── notebooks/
│   └── RetinaCheck_notebook      # EDA, preprocessing, & pre-trained model
│
├── app.py
├── detection.png
├── home.png
├── logo.png
└── README.md
```

---

## 📊 Dataset

- **Source:** *Asia Pacific Tele Ophthalmology Society* (APTOS) ([Kaggle](https://www.kaggle.com/competitions/aptos2019-blindness-detection))
- **Total Images:** 3.662 images
- **Missing Values:** None
- **Duplicate Rows:** None

---

## 🚀 Website View (Streamlit)

### 1. Tampilan Awal
![home](home.png)

### 2. Hasil Deteksi
![detection](detection.png)

---

## 🛠️ Technologies Used

| Library                                       | Purpose                                                             |
|-----------------------------------------------|---------------------------------------------------------------------|
| `numpy`                                       | Numerical computation                                               |
| `pandas`                                      | Data loading and manipulation                                       |
| `opencv-python (cv2)`                         | Image loading and preprocessing                                     |
| `matplotlib`                                  | Data visualization                                                  |
| `seaborn`                                     | Statistical data visualization                                      |
| `tensorflow / keras`                          | Deep learning framework for model building & training               |
| `EfficientNetB4`, `DenseNet121`, `ResNet50V2` | Pretrained CNN backbones for transfer learning                      |
| `scikit-learn`                                | Train-test split and evaluation metrics (F1, QWK, confusion matrix) |
| `os`, `glob`, `random`                        | File handling and reproducibility utilities                         |

---

## 📌 Notes

- Catatan: Hasil analisis ini murni berbasis kecerdasan buatan (AI) sebagai deteksi awal. Harap konsultasikan kembali dengan Dokter Spesialis Mata untuk diagnosis lebih lanjut!

---

## 👤 Author

**Cheisa Billy Putra Antoni**<br>**Muthia Az Zahra**<br>**Farah Maulidya Ariesta**<br>📅 July 4, 2026