สร้างไฟล์ templates/themes/dialog.html
```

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