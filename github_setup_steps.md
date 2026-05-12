# 🐙 رفع المشروع على GitHub

## الخطوات:

### 1️⃣ إنشاء مستودع جديد
1. اذهب إلى github.com
2. اضغط "New repository"
3. اسم المستودع: discord-license-bot
4. اختر Public
5. اضغط "Create repository"

### 2️⃣ رفع الملفات
افح cmd أو terminal في مجلد المشروع واكتب:

```bash
git init
git add .
git commit -m "Initial commit - Discord License Bot"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/discord-license-bot.git
git push -u origin main
```

### 3️⃣ الملفات التي سيتم رفعها:
✅ bot.py
✅ requirements.txt
✅ Dockerfile
✅ .gitignore
❌ .env (لا ترفعه - سيتم إضافته في Railway)
❌ license_keys.json (سيتم إنشاؤه تلقائيًا)

## 🎯 النتيجة:
المشروع جاهز للرفع على Railway
