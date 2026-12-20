# 使用YOLOv5进行目标检测建立石油化工工业仪器仪表自动化识别 结合OpenCV进行图像处理和读数识别，Django作为后端框架，MySQL作为数据库，并使用前端技术构建用户界面
@[toc]


石油化工工业仪器仪表自动化识别、
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/8af4b9fa0b544f308d818a96de1dece7.png)

数字式仪表读数识别、指针式仪表读数识别
使用YOLOv5+Django+OpenCV+MySQL 数据可视化等
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/f1afefe1751043e0a49bb100ac2e497c.png)

预实现功能：
包括可视化数据统计，数字式仪表读数识别，指针式仪表读数识别，历史识别信息统计，用户管理，登录注册等等![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/5ff99a8d0cff4bc8aaa147e642dc7169.png)


使用YOLOv5进行目标检测，结合OpenCV进行图像处理和读数识别，Django作为后端框架，MySQL作为数据库，并使用前端技术（如HTML、CSS、JavaScript）构建用户界面。

以下是详细的代码示例和步骤：

### **1. 环境准备**

确保安装了必要的库：
```bash
pip install django opencv-python-headless mysqlclient torch torchvision pyyaml
git clone https://github.com/ultralytics/yolov5.git
cd yolov5
pip install -r requirements.txt
```

### **2. 数据库设计**

创建一个MySQL数据库并设计表结构：
```sql
CREATE DATABASE instrument_recognition;

USE instrument_recognition;

CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50) NOT NULL UNIQUE,
    password VARCHAR(100) NOT NULL,
    email VARCHAR(100)
);

CREATE TABLE recognition_history (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT,
    image_path VARCHAR(255),
    detection_result TEXT,
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id)
);
```

### **3. Django项目设置**

#### **创建Django项目**
```bash
django-admin startproject instrument_project
cd instrument_project
python manage.py startapp instrument_app
```

#### **配置settings.py**
在`instrument_project/settings.py`中添加应用和数据库配置：
```python
INSTALLED_APPS = [
    ...
    'instrument_app',
]

DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': 'instrument_recognition',
        'USER': 'your_username',
        'PASSWORD': 'your_password',
        'HOST': 'localhost',
        'PORT': '3306',
    }
}
```

### **4. 模型定义**

在`instrument_app/models.py`中定义模型：
```python
from django.db import models

class User(models.Model):
    username = models.CharField(max_length=50, unique=True)
    password = models.CharField(max_length=100)
    email = models.EmailField()

class RecognitionHistory(models.Model):
    user = models.ForeignKey(User, on_delete=models.CASCADE)
    image_path = models.CharField(max_length=255)
    detection_result = models.TextField()
    timestamp = models.DateTimeField(auto_now_add=True)
```

### **5. 视图和URL配置**

在`instrument_app/views.py`中定义视图：
```python
from django.shortcuts import render, redirect
from django.contrib.auth import authenticate, login, logout
from .models import User, RecognitionHistory
import cv2
import os
from yolov5.detect import run as yolo_run

def index(request):
    return render(request, 'index.html')

def login_view(request):
    if request.method == 'POST':
        username = request.POST['username']
        password = request.POST['password']
        user = authenticate(username=username, password=password)
        if user is not None:
            login(request, user)
            return redirect('index')
        else:
            return render(request, 'login.html', {'error': 'Invalid credentials'})
    return render(request, 'login.html')

def register_view(request):
    if request.method == 'POST':
        username = request.POST['username']
        password = request.POST['password']
        email = request.POST['email']
        user = User.objects.create_user(username=username, password=password, email=email)
        return redirect('login')
    return render(request, 'register.html')

def logout_view(request):
    logout(request)
    return redirect('login')

def recognize_image(request):
    if request.method == 'POST' and request.FILES['image']:
        image = request.FILES['image']
        # Save the image to a temporary location
        image_path = 'temp/' + image.name
        with open(image_path, 'wb+') as destination:
            for chunk in image.chunks():
                destination.write(chunk)

        # Run YOLOv5 detection
        results = yolo_run(weights='yolov5s.pt', source=image_path, save_txt=True)

        # Process the results and save to database
        detection_result = str(results)
        user = request.user
        history = RecognitionHistory(user=user, image_path=image_path, detection_result=detection_result)
        history.save()

        return render(request, 'result.html', {'results': results})

    return render(request, 'recognize.html')
```

在`instrument_app/urls.py`中配置URL：
```python
from django.urls import path
from . import views

urlpatterns = [
    path('', views.index, name='index'),
    path('login/', views.login_view, name='login'),
    path('register/', views.register_view, name='register'),
    path('logout/', views.logout_view, name='logout'),
    path('recognize/', views.recognize_image, name='recognize'),
]
```

### **6. 前端模板**

在`instrument_app/templates`目录下创建HTML模板文件：
- `index.html`
- `login.html`
- `register.html`
- `recognize.html`
- `result.html`

例如，`index.html`：
```html
<!DOCTYPE html>
<html>
<head>
    <title>仪表识别系统</title>
</head>
<body>
    <h1>仪表识别系统</h1>
    <a href="{% url 'recognize' %}">识别仪表</a>
    <a href="{% url 'logout' %}">退出登录</a>
</body>
</html>
```

### **7. 运行项目**

启动Django开发服务器：
```bash
python manage.py makemigrations
python manage.py migrate
python manage.py runserver
```

访问`http://127.0.0.1:8000/`即可看到仪表识别系统的主页。

### **8. 扩展功能**

- **数据可视化**：可以使用Python的Matplotlib或Plotly库生成图表，并在前端展示。
- **历史识别信息统计**：通过查询数据库中的`RecognitionHistory`表，统计用户的识别记录。
- **用户管理**：可以在后台管理系统中添加、删除和修改用户信息。



