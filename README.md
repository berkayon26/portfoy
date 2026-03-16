# Portföy Risk Analizi — Tüm Platformlar

Mac, Windows ve Mobil (iOS + Android) destekli AI portföy uygulaması.

---

## MASAÜSTÜ (Mac & Windows)

### Gereksinim
Node.js — https://nodejs.org adresinden LTS sürümü indirin

### Çalıştırma
```
npm install
npm start
```

### Kurulum Paketi Oluşturma
```
npm run dist-mac    → Mac için .dmg
npm run dist-win    → Windows için kurulum .exe
```

---

## MOBİL (iPhone & Android) — PWA

PWA olarak telefona kurmak için bu klasördeki dosyaları
ücretsiz bir web sunucusuna yüklemeniz gerekiyor.

### En Kolay Yöntem: Netlify (ücretsiz, 30 saniye)

1. https://app.netlify.com/drop adresine gidin
2. Bu klasörü (portfoy-full) sayfaya sürükleyip bırakın
3. Size bir link verir: örn. https://xyz.netlify.app

### iPhone'a Kurulum (Safari):
1. Verilen linki Safari'de açın
2. Alt menü → Paylaş butonu → "Ana Ekrana Ekle"
3. Uygulama gibi açılır, tam ekran çalışır

### Android'e Kurulum (Chrome):
1. Verilen linki Chrome'da açın
2. "Ana Ekrana Ekle" bildirimi çıkar, kabul edin
3. Uygulama gibi açılır

---

## ÖZELLİKLER

- Anlık fiyatlar (Yahoo Finance)
- Hangi fiyatta almalıyım? (Teknik analiz + AI)
- Al/Sat/Bekle sinyalleri (Groq AI)
- Mum grafik + RSI + MACD + Bollinger + SMA
- Fiyat alarmları
- Portföy geçmiş takibi
- Korelasyon analizi
- Döviz & emtia göstergesi
- Karanlık/aydınlık tema

---

## SORUN GİDERME

"npm: command not found" → Node.js kurun
"Cannot find module 'electron'" → npm install tekrar çalıştırın
Fiyat gelmiyor → İnternet bağlantısını kontrol edin
AI çalışmıyor → Groq API limiti dolmuş olabilir (console.groq.com)
