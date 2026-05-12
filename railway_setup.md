# 🚂 تشغيل البوت على Railway

## 📋 الملفات المطلوبة لـ Railway:

### 1️⃣ Dockerfile
```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

CMD ["python", "bot.py"]
```

### 2️⃣ requirements.txt
```
discord.py==2.3.2
python-dotenv==1.0.0
```

### 3️⃣ bot.py
(نفس الكود الأصلي)

### 4️⃣ .env
```
DISCORD_BOT_TOKEN=MTUwMzcwMDU2OTkxMzY4ODA5NQ.GCpWM7.Hx_xmpG3r5lG-985xh04f5ObE1AB8Wv87lCyOM
```

## 🚀 خطوات التشغيل:

### 1️⃣ رفع المشروع على GitHub
1. أنشئ مستودع جديد
2. ارفع جميع الملفات
3. تأكد من إضافة .gitignore

### 2️⃣ إعداد Railway
1. اذهب إلى railway.app
2. اضغط "New Project"
3. اختر "Deploy from GitHub repo"
4. اختر مستودعك
5. Railway سيكتشف تلقائيًا أنه مشروع Python

### 3️⃣ إعداد المتغيرات
1. اذهب إلى "Settings" → "Variables"
2. أضف متغير جديد:
   - Key: `DISCORD_BOT_TOKEN`
   - Value: `MTUwMzcwMDU2OTkxMzY4ODA5NQ.GCpWM7.Hx_xmpG3r5lG-985xh04f5ObE1AB8Wv87lCyOM`

### 4️⃣ التشغيل
1. اضغط "Deploy"
2. انتظر حتى ينتهي النشر
3. البوت سيعمل تلقائيًا 24/7

## 💰 التكلفة:
- 🆓 5$ مجانية شهريًا
- ⏰ كافية لبوت Discord صغير
- 🔄 يعمل 24/7

## ✨ المميزات:
- 🚀 أداء ممتاز
- 🌍 عالمي
- 📊 مراقبة جيدة
- 🔧 سهل الإدارة
