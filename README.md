# Lane Detection Project / Şerit Tespit Projesi

Bu proje, OpenCV ve NumPy kullanarak video ve görüntülerde yol şeritlerini tespit eden bir Python uygulamasıdır.

## 🚀 Özellikler

- **Video İşleme**: Gerçek zamanlı video akışında şerit tespiti
- **Görüntü İşleme**: Statik görüntülerde şerit analizi
- **Canny Kenar Algılama**: Gelişmiş kenar tespit algoritması
- **Hough Transform**: Çizgi tespiti için matematiksel dönüşüm
- **ROI (Region of Interest)**: İlgi alanı maskeleme
- **Şerit Ortalaması**: Sol ve sağ şeritlerin stabilizasyonu

## 📋 Gereksinimler

- Python 3.8+
- OpenCV (cv2)
- NumPy

## 🛠️ Kurulum

1. Projeyi klonlayın veya indirin:
```bash
git clone <repository-url>
cd finding-lanes
```

2. Sanal ortamı aktifleştirin (varsa):
```bash
source finding_lane/bin/activate
```

3. Gerekli paketleri yükleyin:
```bash
pip install opencv-python numpy
```

## 💻 Kullanım

### Video İşleme
Proje varsayılan olarak `test2.mp4` dosyasını işler:

```bash
python lanes.py
```

Video oynatılırken:
- **'q' tuşu**: Çıkış için
- Video penceresi otomatik olarak açılır

### Görüntü İşleme
Kodda yorum satırı halindeki bölümü aktifleştirerek tek görüntü işleyebilirsiniz:

```python
# Bu bölümün yorum satırlarını kaldırın:
image = cv2.imread("test_image.jpg")
lane_image = np.copy(image)
canny_image = canny(lane_image)
cropped_image = region_of_interest(canny_image)
lines = cv2.HoughLinesP(cropped_image,2,np.pi/180,100,np.array([]),minLineLength=40,maxLineGap=5)
averaged_lines = averaged_slop_intercept(lane_image,lines)
line_image = display_lines(lane_image,averaged_lines)
combo = cv2.addWeighted(lane_image,0.8,line_image,1,1)
cv2.imshow("result",combo)
cv2.waitKey(0)
```

## 🔧 Fonksiyonlar

### `canny(image)`
- Görüntüyü gri tonlamalıya çevirir
- Gaussian blur uygular
- Canny kenar algılama yapar

### `region_of_interest(image)`
- Üçgen şeklinde ROI maskesi oluşturur
- İlgisiz alanları filtreler

### `averaged_slop_intercept(image, lines)`
- Tespit edilen çizgileri sol/sağ şerit olarak ayırır
- Eğim ve kesim noktası ortalaması alır
- Stabil şerit çizgileri oluşturur

### `display_lines(image, lines)`
- Tespit edilen şeritleri görüntü üzerine çizer
- Mavi renkte kalın çizgiler kullanır

### `make_coordinates(image, line_parameters)`
- Eğim ve kesim noktasından koordinat hesaplar
- Şerit çizgilerinin başlangıç/bitiş noktalarını belirler

## 📁 Dosya Yapısı

```
finding-lanes/
├── lanes.py           # Ana program dosyası
├── test_image.jpg     # Test görüntüsü
├── test2.mp4         # Test videosu
├── README.md         # Bu dosya
└── finding_lane/     # Python sanal ortamı
    ├── bin/
    ├── lib/
    └── ...
```

## ⚙️ Parametreler

Aşağıdaki parametreleri ihtiyacınıza göre ayarlayabilirsiniz:

- **Canny Eşikleri**: `cv2.Canny(blur,50,150)` - (50, 150)
- **Hough Parametreleri**: 
  - `rho=2`: Mesafe çözünürlüğü
  - `theta=np.pi/180`: Açı çözünürlüğü
  - `threshold=100`: Minimum oy sayısı
  - `minLineLength=40`: Minimum çizgi uzunluğu
  - `maxLineGap=5`: Maksimum çizgi boşluğu
- **ROI Koordinatları**: `[(200,height),(1100,height),(550,250)]`

## 🎯 Kullanım Örnekleri

### Webcam ile Çalışma
```python
cap = cv2.VideoCapture(0)  # 0 = varsayılan kamera
```

### Farklı Video Dosyası
```python
cap = cv2.VideoCapture("your_video.mp4")
```

## 🐛 Sorun Giderme

**Video açılmıyor?**
- Video dosyasının mevcut olduğundan emin olun
- Dosya yolunu kontrol edin
- Desteklenen video formatlarını kullanın (mp4, avi, etc.)

**Şeritler tespit edilmiyor?**
- ROI parametrelerini kameranıza göre ayarlayın
- Canny eşiklerini değiştirin
- Hough parametrelerini optimize edin

**Performans sorunları?**
- Video çözünürlüğünü düşürün
- Frame atlama ekleyin

## 📝 Lisans

Bu proje eğitim amaçlı oluşturulmuştur. Kendi projelerinizde özgürce kullanabilirsiniz.



**Not**: Bu proje temel şerit tespiti için tasarlanmıştır. Gerçek otomotiv uygulamaları için daha gelişmiş algoritmalar gerekebilir.
