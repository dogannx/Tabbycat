# AGENTS.md — Tabbycat Munazara Turnuva Yonetim Sistemi

Bu dosya her Codex oturumunda **otomatik okunur.** Projenin DNA'si burada tanimlanir.

---

## Oturum Baslangic Talimati

Her oturuma baslamadan once su dosyalari **sirayla** oku:

1. **`docs/progress.md`** → Ne yapildi? Su an neredeyiz?
2. **`docs/todo.md`** → Siradaki gorevler neler?
3. **`docs/senaryo.md`** → Projenin tam urun tanimi ve hedefleri
4. **`docs/tech-decisions.md`** → Teknoloji secimleri, mimari kararlar
5. **`docs/db_schema.md`** → Veritabani semasi (Django modelleri)
6. **`docs/api_endpoints.md`** → REST API endpoint dokumantasyonu

---

## Proje Ozeti

Tabbycat, parlamenter munazara turnuvalari icin acik kaynakli bir kura cekme ve sekmeleme sistemidir. Python/Django + Vue.js + PostgreSQL ile calisir.

**Amac:** Kaynak kodu fork'layip ozellestirip yeniden deploy etmek.

---

## Teknoloji Yigini

```
Backend    : Python 3.11 + Django
Frontend   : Vue.js + Vite + SCSS
Veritabani : PostgreSQL
ORM        : Django ORM
API        : Django REST Framework (DRF)
Realtime   : Django Channels + Redis
Deploy     : Heroku / Render / Docker
```

---

## Proje Klasor Yapisi

```
tabbycat/                        # Django root
├── manage.py
├── settings/                    # Django ayarlari
├── urls.py                      # Ana URL yapilandirmasi
├── templates/                   # Sablonlar + SCSS
├── static/                      # Statik dosyalar
├── locale/                      # i18n
├── participants/                # Takimlar, konusmacilar, hakemler
├── tournaments/                 # Turnuva yonetimi
├── draw/                        # Kura cekimi
├── results/                     # Sonuclar
├── adjallocation/               # Hakem tahsisi
├── adjfeedback/                 # Hakem geri bildirimi
├── standings/                   # Siralama
├── breakqual/                   # Molalar
├── motions/                     # Konular
├── venues/                      # Mekanlar
├── api/                         # REST API
├── users/                       # Kullanicilar
└── ...                          # Diger Django app'ler
```

---

## Calistirma Komutlari

```bash
pipenv install --deploy && npm ci
pipenv shell
cd tabbycat
dj migrate
dj createsuperuser
npm run serve                    # http://localhost:8000
```

---

## Gelistirme Kurallari

1. Django app yapisi korunmali
2. Model degisikliklerinde `makemigrations` + `migrate`
3. Django ORM kullan, raw SQL'den kacin
4. Degisiklik sonrasi testleri calistir: `dj test`
5. i18n: String'lerde `gettext` kullan
6. Minimum degisiklik prensibi

---

## Oturum Sonu Talimati

1. `docs/progress.md` → Yapilanlari ekle
2. `docs/todo.md` → Guncelle
3. `.claude/logs/` → Hata, karar ve migration loglarini kaydet
