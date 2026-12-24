# 💜 BIT SMASH v0.2beta 🎮⚡

> **Cyberpunk Arcade Brick-Breaker PWA** — 30 seviyeli güçlendirme sistemi, günlük görevler, zorluk seçici, CRT tarama çizgileri ve **Firebase Firestore** bulut entegrasyonu ile tarayıcıda çalışan bağımsız arcade oyunu.

![Theme](https://img.shields.io/badge/Theme-Cyberpunk%20Purple-b026ff?style=for-the-badge)
![Stack](https://img.shields.io/badge/Stack-HTML5%20%7C%20CSS3%20%7C%20Vanilla%20JS-9D4EDD?style=for-the-badge)
![Cloud](https://img.shields.io/badge/Backend-Firebase%20Firestore-eab308?style=for-the-badge)
![PWA](https://img.shields.io/badge/PWA-Offline%20Ready-22c55e?style=for-the-badge)

---

## ✨ Özellikler

* 🕹️ **3 Oyun Modu:** **Klasik** (25 seviye + boss), **Sonsuz** (`∞` ölçeklenen dalgalar) ve **Blitz 90S** (zamana karşı yarış).
* 🎚️ **Zorluk Seçici:** **Kolay**, **Normal** ve **Zor** ön ayarları (top hızı, palet genişliği, tuğla HP, can, skor ve jeton çarpanı).
* 🎾 **Dinamik Fizik & Kombo:** Palet vuruş noktasına, gelen top yönüne ve palet hızına göre açı/spin hesabı; seviyelerde topların korunması ve `ROOKIE` → `PURPLEGOD` kombo rozetleri.
* 🛠️ **30 Seviyeli Güçlendirme Marketi:** Toplu satın alma (`UYGUNLARI AL`), sıfırlama ve çoklu top, delici top, kalkan, yavaşlatma gibi güçlendirmeler.
* 📅 **Günlük Görevler & Seri:** Tuğla kırma, kombo ve jeton görevleri ile ardışık gün çarpanı.
* ☁️ **Firebase Bulut Senkronu:** Kayıt-ol ekranı gerektirmeden oyuncu etiketi (`bs_player_tag`) ile **Top-5 Liderlik** (`bit_smash_scores`) ve jeton profili (`bit_smash_profiles`).
* 🌐 **TR / EN Dil Desteği:** Anında Türkçe ve İngilizce arayüz geçişi.
* 📺 **CRT & Mobil Uyum:** Tarama çizgili cyberpunk arayüz, dokunmatik/fare/klavye kontrolü ve `./icon.png` tabanlı PWA desteği.

---

## 📁 Proje Yapısı

```text
├── index.html          # Arayüz, menüler, HUD ve modül/script yüklemeleri
├── style.css           # CRT efekti, mor neon tema ve taşmasız menü düzeni
├── game.js             # Oyun döngüsü, çarpışma fiziği, görevler ve 30 yükseltme
├── firebase-scores.js  # Firebase Firestore liderlik & profil senkronizasyonu
├── manifest.json       # PWA kimliği ve ./icon.png yapılandırması
├── sw.js               # Çevrimdışı önbellekleme servis çalışanı
└── icon.png            # Uygulama ve favicon ikonu
```
---

### 🎮 Kontroller

Kontrol İşlev
⬅️ ➡️ / A D Paleti hareket ettir

🖱️ Fare / 📱 Dokunmatik Hassas palet konumlandırma

P / Esc Duraklat / Devam et
---

🚀 Yayın & Notlar
En sağlıklı bulut ve PWA davranışı için file:// yerine Vercel, GitHub Pages veya yerel bir HTTP sunucusu üzerinden aç.

Önbellek/sorgu kaynaklı geçici kopmalarda oyun yerel rekorlara düşer; sw.js önbellek sürümünü güncelleyerek yenileme yapabilirsin.
---
Yapımcı: Purpleguy (SGM / Purplelabs)
---
