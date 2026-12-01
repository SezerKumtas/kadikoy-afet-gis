# 🌊 Kadıköy AfetGIS — Tsunami Duyarlılığı ve Tahliye Haritası

**OpenGIS Türkiye 2026 Güz Atölyesi (Takım 1 — AfetGIS)** kapsamında geliştirilen bu proje, İstanbul'un Kadıköy ilçesindeki dört kıyı mahallesinde (**Caferağa, Osmanağa, Zühtüpaşa ve Fenerbahçe**) tsunami/su baskını duyarlılığını ve mevcut AFAD toplanma alanlarının mekânsal erişilebilirliğini analiz eden interaktif bir WebGIS uygulamasıdır.

🔗 **Canlı Uygulama:** [https://kadikoy-afet-gis.vercel.app](https://kadikoy-afet-gis.vercel.app) *(Vercel linkini buraya ekle)*

---

## 🎯 Özellikler

* **Çoklu Analiz Katmanları:** Harita üzerinden tek tıkla **Su Baskını Duyarlılığı** (≤3m, 3–5m, 5–10m, >10m), **Yaya Erişilebilirliği** (0–5, 5–10, 10–15 dk ve kapsam dışı) ve **Müdahale Önceliği** (1–5. derece) görünümleri arasında geçiş yapılabilir.
* **Bina Bazlı Bilgi Kartı:** Çalışma alanındaki **4.712 yapıdan** herhangi birine tıklandığında yapının duyarlılık sınıfı, erişim süresi, müdahale önceliği ve adres bilgileri görüntülenir.
* **En Yakın Toplanma Alanı & Tahliye Rotası:** Tıklanan binanın merkezine en yakın **AFAD toplanma alanı** (12 nokta arasından) tarayıcı tarafında anlık olarak hesaplanır.
* **Gerçek Yaya Rotası & Navigasyon:** OSRM API üzerinden harita üzerinde yürüyüş rotası (mesafe ve tahmini süre ile) çizdirilebilir veya doğrudan **Google Haritalar** üzerinden yaya yol tarifi başlatılabilir.
* **Sunucusuz (Serverless) Mimari:** Veriler optimize edilmiş statik GeoJSON formatında sunulduğu için veritabanı bakımı gerektirmez ve yüksek hızda çalışır.

---

## 🛠️ Kullanılan Teknolojiler ve Veri Kaynakları

* **Mekânsal Analiz & Veri Üretimi:** QGIS, Copernicus DEM (30m), OpenStreetMap (Overpass / QuickOSM), AFAD Toplanma Alanları Envanteri
* **Web Haritalama:** MapLibre GL JS, Carto Positron Altlık Haritası
* **Mekânsal Hesaplama & Rotalama:** Turf.js (`centroid`, `nearestPoint`, `distance`), OSRM Public Routing API
* **Yayınlama:** GitHub & Vercel

---

## 📂 Proje Yapısı

```text
kadikoy-afet-gis/
├── index.html                    # Ana uygulama (HTML, CSS, JS)
├── data/
│   ├── binalar.geojson           # Duyarlılık, erişim ve öncelik işlenmiş binalar (EPSG:4326)
│   ├── toplanma_alanlari.geojson # 12 AFAD toplanma alanı noktası (EPSG:4326)
│   └── mahalleler.geojson        # 4 mahalle idari sınırı (EPSG:4326)
└── img/
    ├── opengis.png
    └── afetgis.jpg
