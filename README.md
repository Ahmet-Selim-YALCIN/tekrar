# Tekrar — YKS Spaced Repetition & Study Tracker

[English](#-english) | [Türkçe](#-türkçe)

[![Live Demo](https://img.shields.io/badge/Live%20Demo-tekrar--app.web.app-C4452D?style=for-the-badge)](https://tekrar-app.web.app)
[![License: MIT](https://img.shields.io/badge/License-MIT-3D7A64?style=for-the-badge)](LICENSE)

---

## 🇬🇧 English

**Tekrar** is a web application built for students preparing for **YKS** (Turkish University Entrance Examination). Aligned with the updated **Türkiye Yüzyılı Maarif Modeli** curriculum (9th, 10th, and 11th grades), it uses a scientific **Spaced Repetition** algorithm based on the **Ebbinghaus Forgetting Curve** to optimize long-term memory retention.

🔗 **Live App:** [https://tekrar-app.web.app](https://tekrar-app.web.app)

### Key Features
* **Scientific Spaced Repetition:** Schedules reviews dynamically across progressive intervals (1 → 3 → 7 → 14 → 30 → 60 → 90 days) with 4-level recall feedback (*Forgot, Hard, Remembered, Very Easy*) and live memory strength tracking.
* **Updated Maarif Model Curriculum:** Granularly structured 9th, 10th, and 11th-grade topics organized into **Stage 1 (TYT)** and **Stage 2 (AYT)** with subject-based filtering.
* **YKS Field Filtering (SAY / EA / SÖZ / DİL):** Automatically filters 11th-grade AYT subjects and progress statistics based on the student's academic track.
* **Cloud Sync & Guest Mode:** Email/Password and Google Sign-In with real-time cloud syncing, plus a local Guest Mode with JSON backup/restore.
* **Visual Tracking:** Interactive monthly review calendar, live Ebbinghaus Forgetting Curve graph, and light/dark editorial notebook themes.

### Tech Stack
* **Frontend:** HTML5, CSS3, Vanilla JavaScript
* **Backend & Hosting:** Firebase Authentication, Cloud Firestore, Firebase Hosting, Firebase Analytics

---

## 🇹🇷 Türkçe

**Tekrar**, **YKS** sınavına hazırlanan öğrenciler için geliştirilmiş, güncel **Türkiye Yüzyılı Maarif Modeli** (9, 10 ve 11. sınıf) müfredatına uyumlu bir akıllı tekrar ve konu takip uygulamasıdır. **Ebbinghaus Unutma Eğrisi** ve **Aralıklı Tekrar (Spaced Repetition)** algoritmasıyla çalışılan konuların unutulmasını engeller.

🔗 **Canlı Uygulama:** [https://tekrar-app.web.app](https://tekrar-app.web.app)

### Öne Çıkan Özellikler
* **Bilimsel Aralıklı Tekrar:** Konuları 1 → 3 → 7 → 14 → 30 → 60 → 90 günlük bilimsel basamaklarla planlar; 4 aşamalı hatırlama değerlendirmesi (*Unuttum, Zorlandım, Hatırladım, Çok Kolay*) ile sonraki tekrar tarihini dinamik olarak ayarlar.
* **Güncel Maarif Modeli Müfredatı:** 9, 10 ve 11. sınıf dersleri tek tek ayrılmış konu başlıklarıyla **1. Aşama (TYT)** ve **2. Aşama (AYT)** olarak düzenlenmiş, ders bazlı filtrelenebilir yapıdadır.
* **YKS Alan Seçimi (SAY / EA / SÖZ / DİL):** Seçilen alana göre 11. sınıf AYT derslerini ve ilerleme istatistiklerini otomatik filtreler.
* **Bulut Hesabı ve Misafir Modu:** E-posta/Şifre ve Google ile giriş, cihazlar arası anlık bulut senkronizasyonu; ayrıca hesap açmadan kullanılabilen yerel Misafir Modu ve JSON yedekleme desteği sunar.
* **Görsel Takip:** Etkileşimli aylık tekrar takvimi, canlı Ebbinghaus Unutma Eğrisi grafiği ve göz yormayan açık/koyu defter teması.

### Kullanılan Teknolojiler
* **Arayüz:** HTML5, CSS3, Vanilla JavaScript
* **Altyapı & Yayın:** Firebase Authentication, Cloud Firestore, Firebase Hosting, Firebase Analytics

---

### Development Note
This project was designed, directed, and deployed by me with AI-assisted coding (Gemini). Product architecture, curriculum alignment with the *Türkiye Yüzyılı Maarif Modeli*, UI/UX decisions, and Firebase integration were iteratively refined and tested throughout development.


### Geliştirme Notu
Bu proje, yapay zekâ destekli geliştirme (Gemini) kullanılarak tarafımdan tasarlanmış, yönlendirilmiş ve yayına alınmıştır. Ürün mimarisi, *Türkiye Yüzyılı Maarif Modeli* müfredat uyumu, arayüz/tasarım kararları ve Firebase entegrasyonu geliştirme sürecinde adım adım test edilip şekillendirilmiştir.

---

## License / Lisans
MIT License — [LICENSE](LICENSE)