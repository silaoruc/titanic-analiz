# 🚢 Titanic — Hayatta Kalma Analizi

## 📌 Proje Amacı
Titanic kazasında kimlerin hayatta kaldığını ve hangi faktörlerin hayatta kalmayı etkilediğini analiz etmek.

## 📊 Veri Seti
- **Kaynak:** [Kaggle Titanic](https://www.kaggle.com/c/titanic) (GitHub üzerinden açık kopya)
- **Boyut:** 891 yolcu, 12 sütun
- **Hedef değişken:** `Survived` (0 = öldü, 1 = yaşadı)
- **Genel hayatta kalma oranı:** %38

## 🧹 Veri Temizleme Adımları
| İşlem | Gerekçe |
|-------|---------|
| `Cabin` sütunu silindi | %77'si boş — güvenilmez |
| `Age` eksikleri cinsiyete göre medyanla dolduruldu | Erkek medyanı 29, kadın medyanı 27 — cinsiyet farkını korumak için |
| `Embarked` eksik 2 satır silindi | Toplamın %0.2'si — ihmal edilebilir |

**Sonuç:** 889 satır, 11 sütun, **eksik veri yok** ✅

## 🔍 Temel Bulgular

### 1. Cinsiyet en güçlü sinyal
- Kadınlar: **%74** hayatta kaldı
- Erkekler: **%19** hayatta kaldı
- **4 kat fark** — en keskin ayrım

### 2. Sınıf da güçlü
- 1. sınıf: **%63**
- 2. sınıf: **%47**
- 3. sınıf: **%24**

### 3. Cinsiyet + Sınıf kombinasyonu en güçlü
| Sınıf | Kadın | Erkek |
|-------|-------|-------|
| 1. sınıf | **%97** | %37 |
| 2. sınıf | %92 | %16 |
| 3. sınıf | %50 | **%14** |

**En yüksek:** 1. sınıf kadın (%97) — **En düşük:** 3. sınıf erkek (%14) → **7 kat fark**

### 4. Yaş tek başına orta-güçlü
- Çocuklarda (0-10 yaş) hayatta kalma yüksek
- Ancak cinsiyetle karışmış — yaşın gerçek etkisi için cinsiyete göre ayrı bakmak gerekir

## 💡 İş Yorumu
> "Sadece 'kadınlar kurtarıldı' demek yanıltıcı. Sınıf+cinsiyet kombinasyonu, tahliye stratejisinin sınıf körü olduğunu gösteriyor. İş hayatında da segmentasyonu tek değişkenle değil, kombinasyonla yapmalıyız — yoksa yanlış hedef kitleye yatırım yaparız."

## 🛠️ Kullanılan Araçlar
- Python 3.11, pandas, numpy, matplotlib, seaborn
- Google Colab

## 📁 Dosyalar
- `01_titanic_analiz.ipynb` — Tüm analiz kodu

## 🚀 Nasıl Çalıştırılır?
1. Google Colab'da notebook'u aç
2. **Runtime → Run all** (tüm hücreleri sırayla çalıştırır)

## 🚀 Colab'da Aç
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/129Z1g2ATb_aMUpo5_bddszFvlU1d1_UC?usp=sharing)
