## สร้าง Theme
สร้างไฟล์ templates/themes/dialog.html
```html

<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="UTF-8">
        <meta http-equiv="X-UA-Compatible" content="IE=edge">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>kms</title>
        {% load bootstrap5 %}
        {% bootstrap_css %}
        {% bootstrap_javascript %}
        {% load static %}
</head>
<body class="bg-light">
    <div class="container">
        {% block page %}
        {% endblock %}
    </div>
</body>
</html>
```

## วิธีใช้ Theme
สร้างไฟล์ `templates/permission_app/login.html`
```html
{% extends 'themes/dialog.html' %}
{% block page %}

<div class="card mt-5 py-4">
    <div class="card-body">
        <div class="text-center">
            <h1 class="text-center">Knowledge Management System</h1>
            <a href="" class="btn btn-primary my-3">ADFS Login</a>
        </div>
    </div>
</div>

{% endblock %}
```