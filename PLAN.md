# YOLO Nesne Tespiti Ödevi — Uygulama Planı (Google Colab)

**Teslim:** 6 Aralık 2026, 23:50 — Sabis'e tek PDF (çalıştırılmış Jupyter/Colab notebook'undan export).
**Bugün:** 28 Kasım 2026 → ~8 gün var.

## Çalışma şekli
- Notebook (`yolo_object_detection.ipynb`) bu klasörde yazılır → Colab'da **Dosya → Notebook yükle** ile açılır.
- Kod **Colab'da, T4 GPU** üzerinde çalıştırılır. Hata çıkarsa çıktı buraya yapıştırılır, düzeltilir.
- Eğitim çıktıları (`runs/`) **Google Drive**'a kaydedilir → bağlantı koparsa `best.pt` ve grafikler kaybolmaz.

## Temel kararlar
| Konu | Seçim | Neden |
|---|---|---|
| Ortam | **Google Colab, T4 GPU (16 GB)** | Kurulum yok, veri seti küçük → ücretsiz kota yeterli |
| Model | **YOLOv8n** (alternatif: YOLO11n / YOLOv8s) | Ödevde adı geçiyor, hızlı |
| Kütüphane | `ultralytics` | Loss eğrileri, PR eğrisi, confusion matrix'i otomatik üretir |
| Veri seti | **Roboflow – Aquarium Combined v2 (raw-1024)**: `brad-dwyer/aquarium-combined`, 7 sınıf, 638 görüntü, 448/127/63, augmentation yok, CC BY 4.0 | Küçük, hazır bölünmüş, sınıf dengesizliği tartışmaya malzeme verir |
| Eğitim | 50–100 epoch, imgsz=640, batch=16, optimizer=auto, lr0=0.01, patience=20 | T4'te ~15–30 dk |
| Notebook dili | İngilizce (ödev İngilizce) | — |

## Kurallar (ödevden)
- **Tüm kod hücreleri çalıştırılmış ve çıktıları PDF'te görünür olmalı.**
- **Test seti eğitimde veya model seçiminde KULLANILMAYACAK.** `best.pt` yalnızca validation'a göre seçilir;
  test en sonda bir kez `model.val(split="test")` ile değerlendirilir.

## Adımlar

### 1. Colab hazırlığı (senin yapacakların)
- Çalışma zamanı → Çalışma zamanı türünü değiştir → **T4 GPU**.
- Roboflow hesabı aç, API key'i al → Colab sol menü **🔑 Secrets**'a `ROBOFLOW_API_KEY` adıyla ekle
  (key kodda/PDF'te görünmesin).

### 2. Notebook — `yolo_object_detection.ipynb`
**0. Setup**
- `!nvidia-smi`, `pip install ultralytics roboflow`, Drive mount, çalışma klasörü `/content/drive/MyDrive/yolo_hw2`.
- Secrets'tan API key okuyup Aquarium'u **YOLOv8 formatında** indir (`data.yaml` hazır gelir).

**1. Dataset**
- Açıklama (markdown): kaynak, sınıflar, görüntü sayıları.
- train/valid/test görüntü sayıları + sınıf başına kutu sayısı tablosu ve bar grafiği.
- **4 eğitim görüntüsü** GT kutuları ve etiketleriyle (YOLO txt label'larını okuyup matplotlib ile çizen fonksiyon).

**2. Model Training**
- Mimari/varyant açıklaması (backbone, neck, anchor-free decoupled head), `model.info()` ile parametre sayısı.
- Hiperparametre tablosu: epoch, batch, imgsz, lr0, optimizer, GPU (`torch.cuda.get_device_name()`).
- `model.train(data=..., project=Drive yolu, ...)` — log çıktısı PDF'i şişirmesin diye kısa tutulur.

**3. Evaluation & Metrics**
- `results.csv`'den train/val `box_loss`, `cls_loss`, `dfl_loss` eğrileri (kendi matplotlib grafiğimiz) + overfitting yorumu.
- `PR_curve.png` + precision–recall trade-off açıklaması.
- `confusion_matrix_normalized.png` + karışan sınıflar, FP (background satırı), kaçırılan nesneler (background sütunu).
- `model.val(split="val")` → **validation mAP@50 ve mAP@50–95**, sınıf bazlı tablo + metriklerin açıklaması.

**4. Test Inference**
- **5 test görüntüsü** üzerinde tahmin (kutu + sınıf + güven skoru), başarılı/hatalı tespitlerin yorumu.
- `model.val(split="test")` → **test mAP@50 ve mAP@50–95**.

**5. Results & Discussion** (~200 kelime)
- Doğruluk, en iyi/en kötü sınıflar, overfitting, yaygın hatalar, iyileştirme önerileri.

### 3. Çalıştırma (Colab'da)
- Önce `EPOCHS=3` ile hızlı deneme → pipeline uçtan uca çalışıyor mu?
- Sonra tam eğitim. Eğitim boyunca sekme açık kalsın.
- Hata olursa çıktı buraya yapıştırılır → düzeltilir.

### 4. Yorumların yazılması
- Sonuçlar çıktıktan sonra sayılar/grafikler buraya getirilir; markdown yorumları **gerçek sonuçlara göre** yazılır.

### 5. PDF export ve kontrol
- **Runtime → Restart and run all** (eğitim tekrar koşmasın diye: eğitim hücresi `best.pt` varsa atlayacak şekilde yazılır).
- **File → Print → PDF olarak kaydet.**
- PDF'te tüm grafiklerin/görsellerin göründüğünü ve aşağıdaki checklist'i kontrol et.

## Teslim checklist'i
- [ ] Veri seti açıklaması + 4 etiketli eğitim görüntüsü
- [ ] Python kodu + eğitim konfigürasyonu
- [ ] Train/val loss eğrileri
- [ ] PR eğrisi + confusion matrix
- [ ] Validation ve test mAP@50 / mAP@50–95
- [ ] 5 test inference görüntüsü
- [ ] ~200 kelimelik tartışma
- [ ] Tüm hücre çıktıları PDF'te görünür, API key görünmüyor, test seti eğitimde kullanılmamış

## Dosyalar
```
Bu klasör (object_detection/)        Google Drive (MyDrive/yolo_hw2/)
├── PLAN.md                           ├── datasets/aquarium/{train,valid,test}, data.yaml
├── yolo_object_detection.ipynb       └── runs/detect/train/  (best.pt, results.csv, grafikler)
└── yolo_object_detection.pdf  (teslim)
```
