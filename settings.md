[<< กลับไปหน้าหลัก](../home)

---

# Setup Settings.py
ไปที่ไฟล์ `kms/settings.py`

### ALLOWED_HOSTS
ค้นหา ALLOWED_HOSTS แล้วแทนที่ด้วยโค้ดด้านล่าง
```
ALLOWED_HOSTS = ['localhost', '127.0.0.1', 'kms.mahidol.ac.th', 'idp.mahidol.ac.th'] 
```

---

### INSTALLED_APPS
ค้นหา INSTALLED_APPS แล้วเพิ่ม `'django.contrib.humanize',` ต่อท้าย
> [django.contrib.humanize](https://docs.djangoproject.com/en/5.1/ref/contrib/humanize/) เป็น pageage ที่มาพร้อมกับ Django มีประโยชน์ในการทำให้ข้อมูลเชิงตัวเลขและวันที่ที่ปรากฏในเว็บไซต์ดูเป็นธรรมชาติและเข้าใจง่ายมากขึ้น โดยจะแปลงข้อมูลดิบให้เป็นรูปแบบที่มนุษย์อ่านแล้วเข้าใจได้ทันที

```
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'django.contrib.humanize',
]
```

---

### TEMPLATES > DIRS
เพิ่ม `'DIRS': [os.path.join(BASE_DIR, 'templates')],` และ `'django.template.context_processors.media',`
```
TEMPLATES = [
    {
        'BACKEND': 'django.template.backends.django.DjangoTemplates',
        'DIRS': [os.path.join(BASE_DIR, 'templates')],
        'APP_DIRS': True,
        'OPTIONS': {
            'context_processors': [
                'django.template.context_processors.debug',
                'django.template.context_processors.request',
                'django.contrib.auth.context_processors.auth',
                'django.contrib.messages.context_processors.messages',
                'django.template.context_processors.media',
            ],
        },
    },
]
```

---

### THAI LANGUAGE
ค้นหา `LANGUAGE_CODE`, `TIME_ZONE`, `USE_I18N` และ `USE_TZ` แล้วแทนที่ด้วยโค้ดด้านล่าง
```
LANGUAGE_CODE = 'th'
TIME_ZONE = 'Asia/Bangkok'
USE_I18N = True
USE_L10N = True
USE_TZ = True
```

---

### STATIC_URL
ค้นหา `STATIC_URL` แล้วแทนที่ด้วย 
```
PROJECT_ROOT = os.path.normpath(os.path.dirname(__file__))
STATIC_ROOT = os.path.join(PROJECT_ROOT, 'static')
STATIC_URL = '/static/'
MEDIA_ROOT = os.path.join(BASE_DIR, 'media')
MEDIA_URL = '/media/'
```

---

### USE_DJANGO_JQUERY
เพื่อให้สามารถใช้ jQuery ใน template ได้เลยโดยไม่ต้องทำการ include ไฟล์ jQuery เพิ่มเติม
```
# เพิ่มบรรทัดนี้ต่อท้าย

USE_DJANGO_JQUERY = True
```

---

### SESSION
ตั้งค่าให้ session ของผู้ใช้จะหมดอายุลงเมื่อผู้ใช้ปิดเบราว์เซอร์ และกำหนดอายุของ cookie ที่ใช้เก็บ session เป็น 86400 วินาที ซึ่งเทียบเท่ากับ 1 วัน
```
# เพิ่มบรรทัดนี้ต่อท้าย

SESSION_EXPIRE_AT_BROWSER_CLOSE = True
SESSION_COOKIE_AGE = 86400
```

