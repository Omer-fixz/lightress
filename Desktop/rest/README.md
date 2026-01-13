# تطبيق لوحة تحكم المطاعم السودانية

تطبيق شامل لإدارة المطاعم السودانية مع نظام طلبات فوري وتقارير تحليلية.

## 🚀 التشغيل السريع

### الطريقة الأولى: استخدام ملفات التشغيل
```bash
# تثبيت المكتبات
install.bat

# تشغيل التطبيق
run.bat
```

### الطريقة الثانية: التشغيل اليدوي
```bash
# تثبيت مكتبات الخادم
npm install

# تثبيت مكتبات العميل
cd client
npm install
cd ..

# تشغيل الخادم والعميل معاً
npm run dev
```

## 🌐 الوصول إلى التطبيق

- **العميل:** http://localhost:3000
- **الخادم:** http://localhost:5000

## ✅ الميزات المتاحة حالياً

### 🔐 نظام المصادقة
- تسجيل الدخول
- إنشاء حساب جديد
- تسجيل الخروج
- حماية الصفحات

### 🏪 إدارة المطعم
- لوحة تحكم رئيسية
- عرض معلومات المطعم
- حالة الاتصال (Online/Offline)

### 🔧 البنية التقنية
- **Frontend:** React.js مع Tailwind CSS
- **Backend:** Node.js مع Express
- **Database:** Firebase Firestore
- **Auth:** Firebase Authentication
- **Images:** Cloudinary
- **Real-time:** Socket.io

## 📁 هيكل المشروع

```
.
├── server/
│   ├── index.js          # الخادم الرئيسي
│   └── .env              # متغيرات البيئة
├── client/
│   ├── src/
│   │   ├── App.jsx       # التطبيق الرئيسي (مبسط)
│   │   ├── App.css       # التنسيقات
│   │   └── index.css     # Tailwind CSS
│   ├── .env              # متغيرات البيئة
│   └── package.json
├── package.json
├── install.bat           # ملف التثبيت
├── run.bat              # ملف التشغيل
└── README.md
```

## 🔧 الإعداد

### متغيرات البيئة

**server/.env:**
```
PORT=5000
CLOUDINARY_CLOUD_NAME=ml_default
CLOUDINARY_API_KEY=924487613446153
CLOUDINARY_API_SECRET=ixqPGfS53czf9sO5-tZqCA2IVUE
REACT_APP_FIREBASE_API_KEY=AIzaSyDboo494XXXC8gF6iYsvVuS5xlu20Ho4kc
REACT_APP_FIREBASE_AUTH_DOMAIN=fixz123.firebaseapp.com
REACT_APP_FIREBASE_PROJECT_ID=fixz123
REACT_APP_FIREBASE_STORAGE_BUCKET=fixz123.firebasestorage.app
REACT_APP_FIREBASE_MESSAGING_SENDER_ID=326873831326
REACT_APP_FIREBASE_APP_ID=1:326873831326:web:21cbb8e10603fd2070288f
```

**client/.env:**
```
REACT_APP_FIREBASE_API_KEY=AIzaSyDboo494XXXC8gF6iYsvVuS5xlu20Ho4kc
REACT_APP_FIREBASE_AUTH_DOMAIN=fixz123.firebaseapp.com
REACT_APP_FIREBASE_PROJECT_ID=fixz123
REACT_APP_FIREBASE_STORAGE_BUCKET=fixz123.firebasestorage.app
REACT_APP_FIREBASE_MESSAGING_SENDER_ID=326873831326
REACT_APP_FIREBASE_APP_ID=1:326873831326:web:21cbb8e10603fd2070288f
REACT_APP_API_URL=http://localhost:5000
REACT_APP_CLOUDINARY_CLOUD_NAME=ml_default
REACT_APP_CLOUDINARY_UPLOAD_PRESET=unsigned
```

## 🔄 الخطوات التالية

### المرحلة القادمة:
- [ ] إدارة المنيو (CRUD)
- [ ] نظام الطلبات اللحظي
- [ ] تحديث الأسعار بالجملة
- [ ] لوحة التحليلات

### الميزات المخطط لها:
- [ ] ملف شخصي للمطعم
- [ ] رفع الصور
- [ ] تنبيهات الطلبات
- [ ] تقارير المبيعات
- [ ] إدارة حالة الاتصال

## 🐛 استكشاف الأخطاء

### خطأ: Module not found
```bash
# حذف node_modules وإعادة التثبيت
rm -rf node_modules package-lock.json
npm install
```

### خطأ: Port already in use
```bash
# تغيير المنفذ في .env
PORT=5001
```

### خطأ: Firebase configuration
تأكد من صحة متغيرات Firebase في ملفات .env

## 📞 الدعم

إذا واجهت أي مشاكل، تأكد من:
1. تثبيت Node.js (v14+)
2. تثبيت جميع المكتبات
3. صحة متغيرات البيئة
4. اتصال الإنترنت للوصول إلى Firebase

## 📄 الترخيص

MIT License
