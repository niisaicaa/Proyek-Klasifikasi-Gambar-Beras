# Rice Classification Project

## Deskripsi
Project ini merupakan implementasi Convolutional Neural Network (CNN) untuk klasifikasi jenis beras menggunakan dataset **Rice Image Dataset**. Dataset memiliki 5 kelas:
- Karacadag
- Basmati
- Jasmine
- Arborio
- Ipsala

Total gambar dalam dataset sudah di-split menjadi **train (70%)**, **validation (15%)**, dan **test (15%)** untuk memastikan model dapat dievaluasi secara objektif.

## Model
- Model dibangun menggunakan **Keras Sequential**.
- Menggunakan layer **Conv2D**, **MaxPooling2D**, **Flatten**, **Dense**, dan **Dropout**.
- Preprocessing meliputi **rescale**, dan **data augmentation** hanya diterapkan pada train set (rotation, shift, flip).
- Target akurasi minimal: 85%.

## Training
- Epochs: 20
- Batch size: 32
- Optimizer: Adam (learning rate 0.001)
- Loss function: Categorical Crossentropy

## Evaluasi
- Model dievaluasi pada test set menggunakan:
  - Accuracy
  - Classification Report (Precision, Recall, F1-Score)
- Training dan validation loss & accuracy ditampilkan dalam plot.

## Format Model
Model disimpan dan dikonversi ke berbagai format:
- **SavedModel**: `saved_model/`
- **TFLite**: `tflite/model.tflite` + `tflite/label.txt`
- **TensorFlow.js (TFJS)**: `tfjs_model/` (model.json + group1-shard1of4.bin)

## Penulis
Anisa Laelatussyiam

## Catatan
- Semua preprocessing dan augmentasi hanya diterapkan pada train set untuk menghindari kebocoran informasi ke validation/test set.
- File `requirements.txt` sudah disediakan untuk menginstal library yang diperlukan.
