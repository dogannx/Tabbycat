# CLAUDE.md — Tabbycat Munazara Turnuva Yonetim Sistemi

Bu dosya her Claude Code oturumunda **otomatik okunur.** Projenin DNA'si burada tanimlanir.

---

## Oturum Baslangic Talimati

Her oturuma baslamadan once su dosyalari **sirayla** oku:

1. **`docs/progress.md`** → Ne yapildi? Su an neredeyiz?
2. **`docs/todo.md`** → Siradaki gorevler neler?
3. **`docs/senaryo.md`** → Projenin tam urun tanimi ve hedefleri
4. **`docs/tech-decisions.md`** → Teknoloji secimleri, mimari kararlar
5. **`docs/db_schema.md`** → Veritabani semasi (Django modelleri)
6. **`docs/api_endpoints.md`** → REST API endpoint dokumantasyonu

> Kullanici belirli bir konuya odaklaniyorsa yalnizca ilgili dosyalari oku. Ayrica asagidaki durumlarda ilgili log dosyalarini **mutlaka** kontrol et:
> - **Bug/Hata Cozerken:** Once `.claude/logs/error_log.md` ve `.claude/logs/bugfix_log.md`
> - **API Entegrasyonunda:** Once `.claude/logs/api_contract_log.md`
> - **Veritabani Semasi Degisiminde:** Once `.claude/logs/db_migration_log.md`
> - **Mimari Bir Karar Alirken:** Once `.claude/logs/decision_log.md`
> - **Frontend UI/UX Akisi Kodlarken:** Once `.claude/logs/ui_flow_log.md`

---

## Proje Ozeti

Tabbycat, parlamenter munazara turnuvalari icin acik kaynakli bir kura cekme ve sekmeleme (tabulation) sistemidir. Austral, British Parliamentary (WUDC), World School, Asian ve diger formatlari destekler.

**Amacimiz:** Tabbycat'in kaynak kodunu fork'layip, kendi ihtiyaclarimiza gore ozellestirip yeniden deploy etmek.

**Temel Ozellikler:**
- Turnuva olusturma ve yonetme
- Hakem tahsisi ve geri bildirim sistemi
- Otomarik kura cekimi (draw generation)
- Oy pusulasi girisi ve sonuc hesaplama
- Siralama (standings) ve molalar (breaks)
- API erisimi (REST)
- Bildirim gonderme (e-posta, push)

---

## Teknoloji Yigini

```
Backend    : Python 3.11 + Django
Frontend   : Vue.js + Vite (asset bundling) + SCSS
Veritabani : PostgreSQL
ORM        : Django ORM
API        : Django REST Framework (DRF) + drf-spectacular (OpenAPI)
Realtime   : Django Channels + Redis (WebSocket)
Auth       : Django built-in auth sistemi
Deploy     : Heroku / Render / Docker
Paket Ynt. : Pipenv (Python) + npm (Node.js)
Dokumantasyon: Sphinx (docs/ klasoru)
```

---

## Proje Klasor Yapisi

```
tabbycat/                        # ANA PROJE DIZINI (Django root)
├── manage.py
├── settings/                    # Django ayarlari
│   ├── core.py                  # Temel ayarlar
│   ├── local.example            # Yerel gelistirme sablonu
│   ├── heroku.py                # Heroku deploy ayarlari
│   ├── docker.py                # Docker ayarlari
│   └── render.py                # Render deploy ayarlari
├── urls.py                      # Ana URL yapilandirmasi
├── templates/                   # Django sablonlari + SCSS
│   └── scss/                    # SCSS kaynak dosyalari
├── static/                      # Derlenmis statik dosyalar (CSS, JS, fonts)
├── locale/                      # Coklu dil destegi (i18n)
│
├── # --- DJANGO UYGULAMALARI (her biri bagimsiz modul) ---
├── participants/                # Takimlar, konusmacılar, hakemler
├── tournaments/                 # Turnuva yonetimi
├── draw/                        # Kura cekimi algoritmasi
├── results/                     # Oy pusulasi ve sonuclar
├── adjallocation/               # Hakem tahsisi
├── adjfeedback/                 # Hakem geri bildirimi
├── standings/                   # Siralama hesaplamalari
├── breakqual/                   # Mola yeterlilikleri
├── motions/                     # Munazara konulari
├── venues/                      # Mekan yonetimi
├── availability/                # Musaitlik takibi
├── checkins/                    # Giris kayitlari
├── notifications/               # Bildirim sistemi
├── privateurls/                 # Ozel URL'ler (hakem/takim)
├── printing/                    # Basim sablonlari
├── importer/                    # Veri iceri aktarma
├── api/                         # REST API (DRF)
├── users/                       # Kullanici yonetimi
├── actionlog/                   # Islem gecmisi
├── options/                     # Turnuva ayarlari
├── divisions/                   # Bolum yonetimi
├── registration/                # Kayit sistemi
├── utils/                       # Yardimci fonksiyonlar
│
# --- KOK DIZIN DOSYALARI ---
Pipfile / Pipfile.lock           # Python paketleri
package.json / package-lock.json # Node.js paketleri
vite.config.js                   # Vite yapilandirmasi
Dockerfile / docker-compose.yml  # Docker yapilandirmasi
Procfile                         # Heroku process tanimlari
deploy_heroku.py                 # Heroku deploy scripti
render.yaml                      # Render deploy yapilandirmasi
docs/                            # Sphinx dokumantasyon kaynaklari
data/                            # Ornek turnuva verileri
bin/                             # Yardimci script'ler
```

---

## Gelistirme Kurallari

1. **Mevcut mimariyi boz** — Django app yapisi korunmali, yeni ozellikler ayri app olarak eklenebilir
2. **Test yaz** — Django TestCase kullan, degisikliklerden once mevcut testleri calistir
3. **SQL injection korumasi** — Django ORM kullan, raw SQL'den kacin
4. **ORM: Django ORM** — Model tanimlamalari `models.py`, sorgular QuerySet API ile
5. **Migration** — Model degisikliklerinde `python manage.py makemigrations` ve `migrate` calistir
6. **Minimum degisiklik** — Hata duzeltirken en az sayida dosyaya dokun
7. **Regresyon kontrolu** — Degisiklik sonrasi tum testleri calistir
8. **i18n** — Tabbycat coklu dil destekler, string'lerde `gettext` kullan

---

## Calistirma Komutlari

```bash
# Ilk kurulum
pipenv install --deploy          # Python paketleri
npm ci                           # Node.js paketleri
pipenv shell                     # Sanal ortami aktif et

# Veritabani
cd tabbycat
dj migrate                       # Migration'lari calistir
dj createsuperuser               # Admin kullanici olustur

# Gelistirme sunucusu
npm run serve                    # Tum servisleri baslat (Django + Vite + SCSS)
# veya tek tek:
npm run serve-django             # Sadece Django (port 8000)
npm run serve-vue                # Sadece Vite dev server

# Build (production)
npm run build                    # Tum asset'leri derle
dj collectstatic                 # Statik dosyalari topla

# Test
dj test                          # Tum testleri calistir
dj test <app_name>               # Belirli app testleri (ornek: dj test draw)

# Docker
docker-compose up                # Tum servisleri Docker ile baslat
```

---

## Django App Yapisi (Her Modul Icin)

Her Django app su standart yapidadir:

```
<app_name>/
├── models.py          # Veritabani modelleri
├── views.py           # View'lar (sayfa mantigi)
├── urls.py            # URL route tanimlari
├── admin.py           # Django admin paneli
├── forms.py           # Form tanimlari
├── tables.py          # Tablo gosterim tanimlari
├── templates/         # HTML sablonlari
├── tests/             # Test dosyalari
├── migrations/        # Veritabani migration'lari
└── utils.py           # Yardimci fonksiyonlar
```

---

## API (Django REST Framework)

Tabbycat, `api/` uygulamasinda REST API sunar:
- DRF ViewSet'ler ve Serializer'lar kullanilir
- OpenAPI dokumantasyonu `drf-spectacular` ile
- Endpoint'ler `/api/v1/` prefix'i altinda

---

## Deploy Secenekleri

| Platform | Dosya | Komut |
|----------|-------|-------|
| Heroku | `deploy_heroku.py`, `Procfile` | `python deploy_heroku.py` |
| Render | `render.yaml` | Render dashboard'dan |
| Docker | `docker-compose.yml` | `docker-compose up` |
| Lokal | `settings/local.example` | `npm run serve` |

---

## Ortam Degiskenleri

```
DATABASE_URL=postgres://user:pass@localhost:5432/tabbycat
SECRET_KEY=...
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1
REDIS_URL=redis://localhost:6379
TIME_ZONE=Europe/Istanbul
```

---

## Slash Komutlari (.claude/commands/)

| Komut | Aciklama |
|---|---|
| `/run-tests` | Testleri calistir ve raporla |
| `/check-progress` | Proje ilerleme durumunu analiz et |
| `/deploy` | Deploy adimlari |

---

## Oturum Sonu Talimati

Her oturum sonunda mutlaka:

1. **`docs/progress.md`** → Bu oturumda yapilanlari tarihiyle ekle
2. **`docs/todo.md`** → Tamamlananlari `[x]` yap, yenileri ekle
3. **Hata ve Test Loglari (`.claude/logs/`):**
   - Karsilasilan kritik hatalari: `.claude/logs/error_log.md`
   - Test sonuclarini: `.claude/logs/test_log.md`
4. **Kritik Karar ve Degisiklik Loglari (`.claude/logs/`)**:
   - Mimari kararlar: `.claude/logs/decision_log.md`
   - API degisiklikleri: `.claude/logs/api_contract_log.md`
   - Migration ozetleri: `.claude/logs/db_migration_log.md`
   - Bug cozumleri: `.claude/logs/bugfix_log.md`

Bu adimlari **atlama.**
