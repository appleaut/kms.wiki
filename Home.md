# Knowledge Management System using Django Framework

## 1. Install Python
https://www.python.org/

```bash
# ติดตั้ง pyenv บน Windows Subsystem for Linux (Ubuntu WSL)
wsl --install 
# เสร็จแล้ว Restart เครื่อง
# แล้วเปิด Windows Subsystem for Linux ใน Turn Windows features on or off
# Restart เครื่อง
# ตั้งค่าใช้ wsl version 1
wsl --set-version Ubuntu 1
# install pyenv สำหรับควบคุม Python version ของแต่ละ project
curl https://pyenv.run | bash
export PYENV_ROOT="$HOME/.pyenv"
export PATH="$PYENV_ROOT/bin:$PATH"
eval "$(pyenv init -)"
# ------------------------------------------------------------
# สำหรับการติดตั้งบน mac ให้ดูที่ link นี้ [pyenv](https://github.com/pyenv/pyenv)
# ------------------------------------------------------------
# ติดตั้ง Python เวอร์ชั่น 3.12.3 (สามารถเปลี่ยนแปลง version ได้ในอนาคต)
pyenv install 3.12.3

# เลือกใช้งาน Python เวอร์ชั่น 3.12.3 (สามารถเปลี่ยนแปลง version ได้ในอนาคต)
pyenv global 3.12.3

# ดู Python เวอร์ชั่นทั้งหมดที่ติดตั้งไว้
pyenv versions 
```

## 2. Create Virtual Environment
```bash
# Create Project Folder
mkdir kms
cd kms

# Create Virsual Environment (สามารถเปลี่ยนแปลง version ได้ในอนาคต)
pip install virtualenv
virtualenv venv --python=python3.12.3
```

## 3. Activate Virsual Environment
```bash
# Activate เพื่อเข้าใช้งาน Virsual Environment บน windows 
Set-ExecutionPolicy Unrestricted --Force 
./venv/Scripts/activate

# Activate Virsual Environment บน Linux or Mac
source venv/bin/activate 

# Deactivate เพื่อออกจาก Virsual Environment
deactivate 
```

## 4. Create Project
```bash
# Install Django Framework ลงใน Virtual Environment
pip install django
pip install --upgrade pip

# Create KMS Project
django-admin startproject kms
cd kms
```

## 5. First migration
เริ่มต้นใช้ db.sqlite3 เป็นฐานข้อมูล ซึ่งสามารถใช้ Database ชนิดอื่นๆ ได้ [(อ้างอิง)](https://docs.djangoproject.com/en/5.1/ref/databases/)
```bash
python manage.py makemigrations
python manage.py migrate 
```

## 6. First Run
```bash
# Run website
python manage.py runserver

# ในที่นี้จะรันด้วย Port 4200 
python manage.py runserver localhost:4200
```

## 7. Open website
- Front End: http://localhost:4200/
- Back End: http://localhost:4200/admin/

## 8. Create Superuser
- Superuser = ผู้ใช้สูงสุด (superadmin)
- Staff = ผู้ที่ใช้งานระบบหลังบ้านได้ (admin)
```bash
python manage.py createsuperuser
```

## 9. Save Package
คล้ายๆ กับ package.json ใน node.js
```bash
# บันทึก package versions ที่มีการติดตั้งใช้งานสำหรับโปรเจค
pip freeze > requirements.txt

# ติดตั้ง package ในไฟล์ requirements.txt ลงบน environment
pip install -r requirements.txt
```

## 10. Setup Settings.py
ตั้งค่าไฟล์ settings.py เบื้องต้น เช่น `ALLOWED_HOSTS`, `INSTALLED_APPS`, `TEMPLATES`, `LANGUAGE`, `STATIC_URL`, `USE_DJANGO_JQUERY`, `SESSION` 
[อ่านเพิ่มเติม](./Settings)


## 11. Create Application
Scalable applications concept  
[อ่านเพิ่มเติม](./Create-App)


## 12. Create Models
[อ่านเพิ่มเติม](./Create-Models)


## 13. Custom Admin
[อ่านเพิ่มเติม](./Custom-Admin)


## 14. Setup bootstrap5
[ที่มา](https://www.w3schools.com/django/django_add_bootstrap5.php)
```bash
# Install django-bootstrap-v5
pip install django-bootstrap-v5

# แล้วเพิ่ม `bootstrap5` ที่ `INSTALLED_APPS` ในไฟล์ `kms/settings.py`

# Collect Static file
python manage.py collectstatic
```

## 15. Set themes
[อ่านเพิ่มเติม](./Set-themes)