# VAE-Fashion-MNIST-TensorFlow

Proyek ini mengimplementasikan **Variational Autoencoder (VAE)** menggunakan TensorFlow/Keras pada dataset **Fashion-MNIST**.

VAE digunakan untuk mempelajari representasi ruang laten (latent space) dari gambar-gambar fashion. Representasi ini kemudian dimanfaatkan untuk tugas rekonstruksi citra dan visualisasi distribusi data.

## 👤 Informasi Penulis

| Keterangan | Detail |
| :--- | :--- |
| **Nama** | **Putri Regina** |
| **NIM** | **41236774** |
| **File Utama** | `VAE_1_41236774.ipynb` |

## 🚀 Fitur Utama

1.  **Implementasi VAE:** Model Encoder dan Decoder menggunakan arsitektur Convolutional Neural Network (CNN).
2.  **Preprocessing Data:** Citra 28x28 Fashion-MNIST diproses dengan padding menjadi 32x32x1.
3.  **Custom Loss Function:** Penggunaan *Custom Training Loop* yang menggabungkan **Reconstruction Loss** (Binary Cross-Entropy) dan **KL Divergence Loss**.
4.  **Visualisasi Ruang Laten:** Proyek menunjukkan visualisasi sebaran data dalam ruang laten 2 dimensi.

## 💾 Dataset dan Preprocessing

* **Nama Dataset:** Fashion-MNIST
* **Ukuran Data:** 60.000 citra pelatihan, 10.000 citra uji.
* **Normalisasi:** Citra dinormalisasi ke rentang `[0, 1]`.
* **Dimensi Input:** `(32, 32, 1)`

## 🧠 Arsitektur Model (VAE)

Dimensi ruang laten (**latent_dim**) disetel ke **2**. 

### 1. Encoder Model

Encoder memetakan citra input `(32, 32, 1)` ke ruang laten (z_mean dan z_log_var).

| Lapisan (Tipe) | Output Shape | Keterangan |
| :--- | :--- | :--- |
| `InputLayer` | (None, 32, 32, 1) | Citra Input |
| `Conv2D` | (None, 16, 16, 32) | Stride 2 |
| `Conv2D` | (None, 8, 8, 64) | Stride 2 |
| `Conv2D` | (None, 4, 4, 128) | Stride 2 |
| `Flatten` | (None, 2048) | |
| `z_mean` (Dense) | (None, 2) | Parameter rata-rata |
| `z_log_var` (Dense) | (None, 2) | Parameter log-variansi |
| **Total Parameter** | **100,868** | |

### 2. Decoder Model

Decoder merekonstruksi citra dari ruang laten kembali ke citra `(32, 32, 1)`.

| Lapisan (Tipe) | Output Shape | Keterangan |
| :--- | :--- | :--- |
| `InputLayer` | (None, 2) | Ruang Laten |
| `Dense` | (None, 2048) | |
| `Reshape` | (None, 4, 4, 128) | |
| `Conv2DTranspose` | (None, 8, 8, 128) | Stride 2 |
| `Conv2DTranspose` | (None, 16, 16, 64) | Stride 2 |
| `Conv2DTranspose` | (None, 32, 32, 32) | Stride 2 |
| `Conv2D` | (None, 32, 32, 1) | Output Citra (Activation: Sigmoid) |
| **Total Parameter** | **246,273** | |

## ⚙️ Detail Pelatihan

* **Optimizer:** Adam
* **Epochs:** 30
* **Batch Size:** 128
* **Fungsi Kerugian Total (Total Loss):**
    $$L = L_{reconstruction} + L_{KL}$$
* **Hasil Pelatihan (Epoch Terakhir):**
    * `total_loss`: 256.2443
    * `reconstruction_loss`: 249.5147
    * `kl_loss`: 6.7296

## 🖼️ Hasil Visualisasi

Notebook ini menyediakan:

1.  **Rekonstruksi Citra:** Menampilkan perbandingan antara citra Fashion-MNIST asli dan citra yang direkonstruksi oleh VAE.
2.  **Peta Ruang Laten:** Plot sebaran yang menunjukkan bagaimana 10 kelas Fashion-MNIST dikelompokkan dalam ruang laten 2 dimensi.
