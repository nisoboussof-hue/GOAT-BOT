# 🐙 تشغيل البوت على GitHub Codespaces

## 📋 المميزات:
- ✅ 60 ساعة مجانية شهريًا
- ✅ بيئة تطوير احترافية
- ✅ أدوات قوية
- ✅ متكامل مع GitHub
- ✅ لا يحتاج إعداد محلي

## 🚀 خطوات التشغيل:

### 1️⃣ إنشاء مستودع GitHub
1. اذهب إلى github.com
2. اضغط "New repository"
3. اسم: discord-license-bot
4. اختر Public
5. اضغط "Create repository"

### 2️⃣ رفع الملفات
في مستودعك الجديد، اضغط "Add file" → "Create new file"

### 3️⃣ إنشاء الملفات المطلوبة:

#### 📄 bot.py
(انسخ الكود الأصلي)

#### 📄 requirements.txt
```
discord.py==2.3.2
python-dotenv==1.0.0
```

#### 📄 .env
```
DISCORD_BOT_TOKEN=MTUwMzcwMDU2OTkxMzY4ODA5NQ.GCpWM7.Hx_xmpG3r5lG-985xh04f5ObE1AB8Wv87lCyOM
```

#### 📄 .gitignore
```
__pycache__/
*.pyc
.env
license_keys.json
```

### 4️⃣ فتح Codespace
1. من المستودع اضغط "<> Code"
2. اختر "Codespaces"
3. اضغط "Create codespace on main"

### 5️⃣ تشغيل البوت
في الطرفية (Terminal) اكتب:
```bash
pip install -r requirements.txt
python bot.py
```

## ⏰ استخدام الساعات المجانية:
- 🆓 60 ساعة شهريًا
- 🔄 تتجدد كل شهر
- ⏱️ كافية للتطوير والتجربة

## 🎯 المميزات:
- 💻 محرر VS Code احترافي
- 🐍 Python مثبت مسبقًا
- 🌐 إنترنت سريع
- 💾 تخزين مؤقت
- 🔧 أدوات تطوير قوية
