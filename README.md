# 🏛️ Caesarea AI — Kayseri Dijital Tur Rehberi

> Roma döneminde **Caesarea Mazaca** olarak bilinen Kayseri'nin akıllı seyahat asistanı.

![Python](https://img.shields.io/badge/Python-3.10-blue)
![RAG](https://img.shields.io/badge/Architecture-RAG-orange)
![Groq](https://img.shields.io/badge/LLM-Groq%20LLaMA%203.3%2070B-green)
![ChromaDB](https://img.shields.io/badge/VectorDB-ChromaDB-purple)
![Gradio](https://img.shields.io/badge/UI-Gradio-yellow)

---
## 🎬 Demo Video

👉 [Demo Videosunu İzle (Google Drive)](https://drive.google.com/file/d/1aMz-zAwwStYyPJz1XqP9Au-NnaJ4MeTP/view?usp=sharing)

---

## 📸 Ekran Görüntüleri

*Yakında eklenecek*

## 🎯 Proje Hakkında

Kayseri'ye gelen turistlerin rehbere ihtiyaç duymadan şehri keşfedebilmesi için geliştirilmiş **RAG tabanlı Türkçe seyahat chatbotu**.

- 📍 Gerçek adres, telefon ve fiyat bilgileri
- 🚌 Resmi otobüs hat numaraları
- ⛷️ Erciyes kayak merkezi detayları
- 🏛️ Tarihi yerler ve müzeler
- 🍽️ Restoran önerileri (Michelin dahil)
- 🗺️ Günlük tur rotaları

---

## 🛠️ Kullanılan Teknolojiler

| Teknoloji | Kullanım |
|---|---|
| **Groq API — LLaMA 3.3 70B** | Dil modeli (hızlı ve ücretsiz) |
| **ChromaDB** | Vektör veritabanı |
| **Sentence Transformers** | Türkçe destekli embedding |
| **LangChain** | Metin parçalama (chunking) |
| **pdfplumber** | PDF okuma |
| **Gradio** | Web arayüzü |
| **Google Colab** | Geliştirme ortamı |

---

## 🏗️ Sistem Mimarisi (RAG)
PDF Yükle → Metin Çıkar → Chunk'a Böl (53 parça)
↓
Embedding Modeli → ChromaDB'ye Kaydet
↓
Kullanıcı Soru Sorar → Vektörleştir
↓
Top 5 Chunk Getir → Groq LLaMA'ya Gönder
↓
Türkçe Cevap
---

## 📊 Proje İstatistikleri

- 📄 **19 sayfa** kapsamlı Kayseri rehberi
- ✂️ **53 chunk** — anlam bazlı parçalama
- 📚 **3 resmi kaynak** — KTB, Büyükşehir Belediyesi, Ulaşım A.Ş.
- ⚡ **2-3 saniye** cevap süresi (Groq API)

---

## 🚀 Kurulum ve Çalıştırma

### 1. Repoyu klonla
```bash
git clone https://github.com/zynpozkk/CaesareaAI.git
```

### 2. Google Colab'da aç
- `kayseri_travel_chatbot.ipynb` dosyasını Colab'a yükle

### 3. API Key ekle
Colab Secrets'a ekle:
- `GROQ_API_KEY` → [console.groq.com](https://console.groq.com)

### 4. Hücreleri sırayla çalıştır
Hücre 1 → Kütüphaneler
Hücre 2 → Groq bağlantısı
Hücre 3 → Ayarlar
Hücre 4 → PDF yükle
...
Hücre 12 → Web arayüzü başlat

### 5. Gradio linkine tıkla 🎉

---

## 💬 Örnek Sorular
"Kayseri'de ne yenir?"
"1 günde Kayseri'yi nasıl gezerim?"
"Erciyes'te kayak fiyatları nedir?"
"Havalimanından şehre nasıl giderim?"
"Mimar Sinan ile ilgili bir yer var mı?"
"Çocuklarla nereye gidebilirim?"

---

## 🔮 Gelecek Geliştirmeler

- [ ] İstanbul, Ankara, İzmir şehirlerinin eklenmesi
- [ ] Sesli soru-cevap özelliği
- [ ] Google Maps entegrasyonu
- [ ] Çok dil desteği (EN, DE, AR)
- [ ] Mobil uygulama

---

## 🎓 Proje Bilgisi

**BTK Akademi** — Büyük Dil Modelleri ve Gelişmiş NLP Uygulamaları Eğitimi  
**Eğitmen:** Murat AYDOĞAN  
**Yıl:** 2026

---


## 📸 Ekran Görüntüleri

(https://raw.githubusercontent.com/zynpozkk/CaesareaAI/main/1.png)

(https://raw.githubusercontent.com/zynpozkk/CaesareaAI/main/2.png)

(https://raw.githubusercontent.com/zynpozkk/CaesareaAI/main/3.png)

(https://raw.githubusercontent.com/zynpozkk/CaesareaAI/main/4.png)

⭐ Beğendiyseniz star atmayı unutmayın!
