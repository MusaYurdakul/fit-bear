<p align="center"><img src="docs/logo.png" width="180" alt="Fit Bear logosu"></p>

# 🐻 Fit Bear — Kişisel Veriye Dayalı Fitness Uygulaması

> 🔒 **Bu proje ticari olarak geliştirilmektedir — kaynak kodu kapalıdır.** Bu depo yalnızca tanıtım amaçlıdır. Demo veya detaylı bilgi için [iletişime geçebilirsiniz](#-i̇letişim).

Antrenman, kardiyo, toparlanma ve beslenmeyi tek yerde takip eden; önerilerini genel kalıplardan değil **kullanıcının kendi verisinden** üreten mobil öncelikli fitness uygulaması. Yakında mobil uygulama olarak yayında.

## ✨ Özellikler

**🏋️ Antrenman**
- Hedefe ve kilo fazına (bulk / cut) göre otomatik plan oluşturucu + **hazır antrenman programları kütüphanesi**
- Set, tekrar ve ağırlık takibi; süpersetler, dinlenme sayacı, tahmini 1RM ve kişisel rekor (PR) tespiti
- **Sesli koç:** dinlenme süresi, son 10 saniye ve sıradaki set sesli okunur
- **3D anatomi animasyonları:** hareketlerin hangi kasları çalıştırdığı animasyonlu vücut modelinde gösterilir
- **Kas ısı haritası:** son 7 gün / 4 haftanın set dağılımı vücut haritası üzerinde
- **İnternet olmadan antrenman:** setler cihazda kaydedilir, bağlantı gelince senkronize edilir
- Hevy ve Strong uygulamalarından antrenman geçmişi aktarımı

**🏃 Kardiyo ve Esneme**
- Kronometreli veya elle kardiyo kaydı, tahmini kalori ve tempo (çevrimdışı da çalışır)
- Rehberli esneme rutinleri: ısınma, soğuma, sabah ve masa başı

**📈 Kişisel öneri motoru**
- Kademeli yüklenme (progressive overload) önerileri: her öneri kanıtıyla birlikte gösterilir
- Öneriler kullanıcı onaylamadan plana uygulanmaz; kabul / ret / erteleme
- Haftalık uyum, kas grubu dengesi ve performans grafikleri

**🥗 Beslenme**
- Kalori ve makro hedefleri, kilo trendine göre kalibrasyon
- **Barkod okuma**, Türk yemekleri kataloğu ve **fotoğraftan kalori tahmini**
- *"Ne yesem?"*: günün kalan kalori ve proteinine göre öğün önerisi
- **Ramazan modu:** sahur/iftar saatleri, hafifletilmiş antrenmanlar, iftar sonrası hatırlatmalar

**❤️ Toparlanma**
- Uyku, dinlenik nabız ve günlük check-in'den **hazırlık skoru**; deload önerileri
- Bluetooth nabız kemeriyle canlı nabız takibi
- Apple Sağlık ve CSV'den veri aktarımı (dosya cihazda işlenir, sunucuya yüklenmez)

**🏆 Motivasyon ve Sosyal**
- Seviye/XP sistemi, rozet aileleri ve hikâye tarzı **yılın özeti** (paylaşılabilir kart)
- Davet linki / QR kod ile arkadaş ekleme, akış, tepki ve yorumlar, kardiyo meydan okumaları
- Web push bildirimleri: antrenman günü, su hatırlatması, haftalık özet

**🤖 Yapay zekâ**
- AI yalnızca motorun ürettiği sonuçları **açıklar**, kendisi hesap yapmaz
- Uydurma sayı koruması: yanıttaki her sayı gerçek veriyle doğrulanır
- AI yalnızca kullanıcının açık izniyle çalışır; ad, e-posta gibi kimlik bilgileri gönderilmez

## 🏗️ Mimari

```
Mobil uygulama (PWA, çevrimdışı öncelikli)
        │
        ▼
API (REST, şema doğrulama) ──► Domain servisleri ──► PostgreSQL
        │
        ▼
Fitness motoru (bağımsız paket, istemci ve sunucuda aynı kurallar)
        │
        ▼
AI açıklama katmanı (sağlayıcıdan bağımsız, onaylı aksiyonlar)
```

- **Monorepo:** web istemcisi, API, fitness motoru ve ortak şemalar ayrı paketler
- **Çevrimdışı öncelikli:** IndexedDB kuyruğu, idempotent senkronizasyon, çoklu cihaz desteği
- **Gizlilik:** sağlık verisi loglanmaz, hesap silme tek işlemde gerçek silmedir, verini dışa aktarabilirsin
- **Kalite:** 85+ test dosyası, 500+ test (birim + veritabanı entegrasyonu) ve uçtan uca (Playwright) testler

## 🛠️ Teknolojiler

`TypeScript` · `React` · `Vite (PWA)` · `TanStack Query` · `Three.js` · `Node.js` · `Fastify` · `Prisma` · `PostgreSQL` · `Zod` · `Web Push` · `Vitest` · `Playwright`

## 🖼️ Ekran Görüntüleri

*Kurgusal bir demo hesapla alınmıştır.*

<p align="center">
  <img src="docs/ana-sayfa.png" width="200" alt="Ana sayfa">
  <img src="docs/antrenman-oncesi.png" width="200" alt="Antrenman öncesi önerilen yükler">
  <img src="docs/antrenman.png" width="200" alt="Antrenman ekranı">
  <img src="docs/anatomi-3d.png" width="200" alt="3D anatomi animasyonu">
</p>
<p align="center">
  <img src="docs/beslenme.png" width="200" alt="Beslenme">
  <img src="docs/ilerleme.png" width="200" alt="Kilo trendi">
  <img src="docs/basarilar.png" width="200" alt="Seviye ve rozetler">
</p>

<p align="center"><sub>Ana sayfa · Kişisel yük önerileri · Antrenman · 3D anatomi · Beslenme · Kilo trendi · Seviye ve rozetler</sub></p>

## 📫 İletişim

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/musa-sefa-yurdakul-19b2b23b6/)
[![Gmail](https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:yurdakulsefamusa@gmail.com)

---

© 2026 Musa Sefa Yurdakul — Tüm hakları saklıdır. Ayrıntılar: [LICENSE](LICENSE).
