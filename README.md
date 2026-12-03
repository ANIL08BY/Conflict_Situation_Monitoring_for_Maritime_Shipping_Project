# Deniz Taşımacılığında Çatışma Durumu İzleme Projesi
**Uydu Termal Anomalilerinin Savaş Kaynaklı Olaylarla İlişkilendirilmesi (Conflict Situation Monitoring for Maritime Shipping)**

## 1. Proje Özeti
Bu proje, küresel deniz taşımacılığı koridorları ve enerji darboğazlarındaki silahlı çatışma faaliyetlerini erken aşamada tespit etmek amacıyla geliştirilmiş uçtan uca bir veri bilimi ve veri mühendisliği hattıdır (*collect → store → query → analyze*). Sistem, **NASA FIRMS (VIIRS 375m)** uydu termal anomali verilerini çok kaynaklı savaş/çatışma haberleriyle (**Google News RSS** ve **GDELT DOC 2.0 API**) birleştirir, **PostgreSQL (Docker)** veritabanında depolar, mekansal-zamansal kümeleme (`Haversine DBSCAN`) uygular ve termal olayların çatışma kaynaklı olup olmadığını makine öğrenmesi modelleriyle sınıflandırır.

### İncelenen Stratejik Deniz ve Enerji Bölgeleri
* **`Red_Sea_Yemen`** – Güney Kızıldeniz, Hudeyde Limanı ve Babülmendep Boğazı (`[41.0, 12.0, 46.5, 18.5]`)
* **`Black_Sea_Ukraine`** – Kuzey Karadeniz, Kırım ve Odesa Liman Koridoru (`[29.5, 44.0, 38.5, 48.0]`)
* **`East_Med_Levant`** – Doğu Akdeniz Kıyı Hattı ve Gaz Sahaları (`[34.0, 31.0, 36.5, 34.5]`)
* **`Persian_Gulf_Hormuz`** – Basra Körfezi, Hürmüz Boğazı ve Endüstriyel Gaz Yakma Sahaları (`[47.5, 24.0, 57.5, 30.5]`)

---

## 2. Depo (Repository) Yapısı

```text
├── Maritime_Conflict_Monitoring.ipynb   # Ana analiz, görselleştirme ve ML çalışma defteri
├── dashboard.png                        # 300 DPI çözünürlüklü çok panelli yönetici özeti (GridSpec)
├── docker-compose.yml                   # PostgreSQL 16 veritabanı konteyner yapılandırması
├── requirements.txt                     # Gerekli Python kütüphaneleri ve sürümleri
└── README.md                            # Kurulum, veritabanı ve yeniden üretim kılavuzu
```

---

## 3. Kurulum ve Çalıştırma Adımları

### Adım 1: Python Ortamının Kurulması
Python 3.8+ (önerilen Python 3.10 veya 3.11) yüklü bir ortamda sanal ortam oluşturun ve bağımlılıkları yükleyin:

```bash
python -m venv venv
# Windows için:
venv\Scripts\activate
# macOS / Linux için:
source venv/bin/activate

pip install -r requirements.txt
```

### Adım 2: Docker ile PostgreSQL Veritabanının Başlatılması
Docker Desktop uygulamasının çalıştığından emin olun. Proje dizininde aşağıdaki komutu çalıştırarak `conflict_monitoring` veritabanını ayağa kaldırın:

```bash
docker compose up -d
```

*(Alternatif olarak tek satırlık `docker run` komutuyla başlatmak isterseniz:)*
```bash
docker run --name proj-postgres \
  -e POSTGRES_USER=proj \
  -e POSTGRES_HOST_AUTH_METHOD=trust \
  -e POSTGRES_DB=conflict_monitoring \
  -p 5432:5432 \
  -d postgres:16
```

Konteynerin çalıştığını doğrulayın:
```bash
docker ps
```

### Adım 3: NASA FIRMS API Anahtarının Tanımlanması (İsteğe Bağlı Canlı Veri Çekimi)
1. Ücretsiz bir `MAP_KEY` almak için [NASA FIRMS API](https://firms.modaps.eosdis.nasa.gov/api/area/) sayfasına e-posta adresinizle kaydolun.
2. Anahtarınızı kod içine yazmadan ortam değişkeni olarak tanımlayın:

```bash
# macOS / Linux:
export FIRMS_MAP_KEY="SIZIN_FIRMS_ANAHTARINIZ"
export LIVE_NEWS_SCRAPE="1"

# Windows (PowerShell):
$env:FIRMS_MAP_KEY="SIZIN_FIRMS_ANAHTARINIZ"
$env:LIVE_NEWS_SCRAPE="1"
```
*(Not: Ortam değişkeni tanımlanmadığında çalışma defteri, tekrarlanabilirliği garanti etmek üzere önceden yapılandırılmış 6 aylık çok bölgeli veri kümesiyle kesintisiz çalışır.)*

### Adım 4: Analizin Yeniden Üretilmesi (Jupyter Notebook)
Jupyter Notebook veya JupyterLab'i başlatın ve tüm hücreleri sırasıyla çalıştırın (`Kernel -> Restart & Run All`):

```bash
jupyter notebook Maritime_Conflict_Monitoring.ipynb
```

---

## 4. Veritabanı Şeması ve Doğrulama
Çalışma defteri çalıştırıldığında `conflict_monitoring` veritabanında aşağıdaki 4 tablo otomatik olarak oluşturulur ve sonraki görevlerde `pd.read_sql()` ile sorgulanır:

| Tablo Adı | Açıklama |
| :--- | :--- |
| `firms_detections` | Temizlenmiş ve güven düzeyi filtrelenmiş VIIRS uydu termal tespitleri |
| `news_articles` | Toplanan savaş/çatışma haber makaleleri ve konum üst verileri |
| `thermal_events` | Haversine DBSCAN (8 km, 2 gün) ile kümelenmiş ayrık termal olaylar |
| `event_matches` | Termal olay – çatışma haberi eşleştirme ve raporlama gecikmesi sonuçları |

Tabloları ve kayıt sayılarını terminalden doğrulamak için:
```bash
docker exec -it proj-postgres psql -U proj -d conflict_monitoring -c "\dt"
docker exec -it proj-postgres psql -U proj -d conflict_monitoring -c "SELECT COUNT(*) FROM firms_detections;"
```

---

## 5. Veri Kaynakları ve Atıflar
* **NASA FIRMS (VIIRS Suomi NPP & NOAA-20):** https://firms.modaps.eosdis.nasa.gov/api/area/
* **Google News RSS Search:** https://news.google.com/rss/search
* **GDELT Project DOC 2.0 API:** https://api.gdeltproject.org/api/v2/doc/doc