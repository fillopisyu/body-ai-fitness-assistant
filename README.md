# Body AI

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini_API-4285F4?style=flat-square&logo=googlegemini&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap_5-7952B3?style=flat-square&logo=bootstrap&logoColor=white)

Kullanıcının hedefine, yaşına, kilosuna ve boyuna göre kişiye özel antrenman programı hazırlayan, yapay zekâ destekli bir fitness asistanı. BTK Hackathon'u için geliştirildi.

## Neler yapabiliyor

- Profil bilgilerine göre yapay zekâ ile kişiselleştirilmiş antrenman planı oluşturur.
- Konuşmayı hatırlayan, fitness odaklı bir sohbet asistanı sunar.
- Hazırlanan programları kaydeder, listeler, siler ve tamamlanma durumunu takip eder ("Programlarım").
- Kontrol panelinde temel istatistikleri gösterir.

## Teknolojiler

Python, Django, Google Gemini API, HTML / CSS / Bootstrap 5 / JavaScript, SQLite, markdown2, marked.js

## Kurulum

Gereksinimler: Python 3.10 veya üzeri (Django 5.2 için) ve Git.

```bash
git clone https://github.com/fillopisyu/body-ai-fitness-assistant.git
cd body-ai-fitness-assistant

python -m venv venv
# Windows: venv\Scripts\activate   |   macOS/Linux: source venv/bin/activate

pip install -r requirements.txt
```

Proje klasöründe bir `.env` dosyası oluşturup Gemini API anahtarınızı ekleyin (örnek için `.env.example`):

```
GEMINI_API_KEY=anahtarınız
```

Veritabanını hazırlayıp sunucuyu başlatın:

```bash
python manage.py migrate
python manage.py runserver
```

Uygulama `http://127.0.0.1:8000/` adresinde açılır. Yönetim paneli (`/admin/`) için `python manage.py createsuperuser` ile bir kullanıcı oluşturabilirsiniz.

## Lisans

MIT
