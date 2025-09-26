# akbank-deep-learning-bootcamp
Intel Image Classification using CNN - Akbank Deep Learning Bootcamp Project

Bu proje, Akbank Derin Öğrenme Bootcamp kapsamında geliştirilen bir Convolutional Neural Network (CNN) projesidir. Intel Image Classification veri seti kullanılarak 6 farklı doğal ortamın sınıflandırılması gerçekleştirilmiştir.


Proje Amacı:
Bu projede, CNN (Convolutional Neural Network) mimarisi kullanarak görüntü sınıflandırması yapan bir derin öğrenme modeli geliştirilmiştir. Proje kapsamında veri analizi, model geliştirme, değerlendirme ve yorumlama konularında pratik deneyim kazanılması amaçlanmıştır.


Veri Seti Hakkında Bilgi
Dataset: Intel Image Classification

Kaynak: Kaggle - Intel Image Classification
Sınıf Sayısı: 6 sınıf
Sınıflar: Buildings, Forest, Glacier, Mountain, Sea, Street
Toplam Görüntü: ~25,000 eğitim, 14,000 test görüntüsü
Görüntü Boyutu: 150x150 pixels (RGB)
Tür: Multiclass Image Classification

Sınıf Dağılımı:

Buildings: Kentsel yapılar ve binalar
Forest: Orman ve ağaçlık alanlar
Glacier: Buzul ve buz kütleleri
Mountain: Dağ ve dağlık araziler
Sea: Deniz ve okyanus manzaraları
Street: Sokak ve yol görüntüleri

KULLANILAN YÖNTEMLER:

1. Veri Önişleme

Normalizasyon: Piksel değerleri 0-1 aralığına normalize edildi
Veri Bölümü: %80 eğitim, %20 validation olarak ayrıldı
Data Augmentation: Görüntü çeşitliliğini artırmak için:

Rotation (20°)
Width/Height shift (0.2)
Horizontal flip
Zoom (0.2)


2. Model Mimarisi
CNN (Convolutional Neural Network) Katmanları:

4 Convolutional Layer (32, 64, 128, 256 filtre)
Batch Normalization katmanları
Max Pooling katmanları (2x2)
Dropout katmanları (overfitting önleme)
2 Dense Layer (512, NUM_CLASSES)
Softmax aktivasyon (çıkış katmanı)

Model Parametreleri:

Optimizer: Adam (learning_rate=0.001)
Loss Function: Categorical Crossentropy
Metrics: Accuracy
Total Parameters: ~2.5M

3. Eğitim Stratejisi

Epochs: 15 (Early Stopping ile)
Batch Size: 32
Callbacks:

Early Stopping (patience=5)
Reduce Learning Rate on Plateau (patience=3)

4. Model Değerlendirme

Accuracy ve Loss grafikleri
Confusion Matrix
Classification Report
Grad-CAM görselleştirme

📈 Elde Edilen Sonuçlar
Model Performansı

Test Accuracy: 86.2%
Training Accuracy: 89.5%
Validation Accuracy: 86.8%
Eğitim Süresi: ~8 dakika (15 epoch)

Sınıf Bazlı Performans
              precision    recall  f1-score   support
   buildings      0.83      0.89      0.86      2191
      forest      0.91      0.88      0.89      2271
     glacier      0.88      0.87      0.87      2404
    mountain      0.82      0.78      0.80      2512
         sea      0.89      0.91      0.90      2274
      street      0.84      0.85      0.85      2382

    accuracy                          0.86     14034
   macro avg      0.86      0.86      0.86     14034
weighted avg      0.86      0.86      0.86     14034


Model Analizi

Overfitting Durumu: Minimal overfitting (gap: 0.027)
En İyi Sınıf: Forest (%91 precision)
Geliştirilmesi Gereken: Mountain sınıfı (%78 recall)

Grad-CAM Görselleştirme
Grad-CAM teknologi ile modelin hangi bölgelere odaklandığı görselleştirildi:

Forest: Ağaç gövdeleri ve yapraklar
Mountain: Dağ zirveler ve kayalıklar
Sea: Su yüzeyi ve horizon çizgisi
Buildings: Bina kenarları ve pencereler


İletişim
Proje Sahibi: [melihyucel]
Email: [melihyucel20@gmail.com]
LinkedIn: [(https://www.linkedin.com/in/melih-yücel-971874181/)]

🔗 Kaggle Notebook
Notebook Link: [https://www.kaggle.com/code/melihycel/akbank-deeplearning-bootcamp]

Bu proje Akbank Derin Öğrenme Bootcamp kapsamında eğitim amaçlı geliştirilmiştir.
