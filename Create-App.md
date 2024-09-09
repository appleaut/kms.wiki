ใน Django แต่ละโครงการ (project) สามารถแบ่งออกเป็นส่วนย่อยที่เรียกว่า แอปพลิเคชัน (application) ซึ่งเปรียบเสมือนโมดูลย่อยที่ทำงานอิสระ แต่สามารถทำงานร่วมกันได้ แอปพลิเคชันเหล่านี้จะประกอบไปด้วย:
- Models: สำหรับกำหนดโครงสร้างของข้อมูล (เช่น ตารางในฐานข้อมูล)
- Views: สำหรับกำหนดตรรกะในการประมวลผลคำขอและสร้าง response
- Templates: สำหรับกำหนดรูปแบบของหน้าเว็บ
- URLs: สำหรับกำหนดเส้นทางการเข้าถึงส่วนต่างๆ ของแอปพลิเคชัน
- Forms: สำหรับจัดการข้อมูลที่รับมาจากผู้ใช้

ทำไมต้องใช้ Application?
- การจัดระเบียบ: ช่วยให้โครงการมีโครงสร้างที่เป็นระเบียบ ทำให้ง่ายต่อการพัฒนาและบำรุงรักษา
- การนำกลับมาใช้ใหม่: สามารถนำแอปพลิเคชันที่สร้างขึ้นไปใช้ในโครงการอื่นได้
- การทำงานร่วมกัน: แอปพลิเคชันต่างๆ สามารถทำงานร่วมกันได้อย่างอิสระ
- การแบ่งงาน: ช่วยให้ทีมงานสามารถแบ่งงานกันพัฒนาได้อย่างมีประสิทธิภาพ

## สร้าง Application ใน Django Project
```bash
python manage.py startapp permission_app
python manage.py startapp content_app
```

## ลงทะเบียน Application ใน `kms/settings.py`
```python
INSTALLED_APPS = [ 
    ...,
    'permission_app', 
    'content_app', 
] 
```

## สร้าง urls.py ให้ app

สร้าง `urls.py` ใน permission_app (`permission_app/urls.py`)
```python
from django.urls import path
from permission_app import views

urlpatterns = [
    path('login/', views.login_page, name='login_page'),
]
```

สร้าง `urls.py` ใน content_app (`content_app/urls.py`)
```python
from django.urls import path
from content_app import views

urlpatterns = [
    path('', views.home_page, name='home_page'),
]
```

## Set routing ศูนย์กลาง
เตรียม Routing สำหรับ permission_app และ content_app ที่ `kms/urls.py`
> ในส่วนนี้เราถือโอกาสเพิ่ม routing ของ media ไฟล์ไดด้วยเลย
```python
from django.contrib import admin
from django.urls import path, include
from django.views.generic import RedirectView
from django.conf.urls.static import static
from django.conf import settings

# Change title of admin site
admin.site.site_header = 'Knowledge Management System'

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', RedirectView.as_view(url='content/')),
    path('permission/', include('permission_app.urls')),
    path('content/', include('content_app.urls')),
] + static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)
```

