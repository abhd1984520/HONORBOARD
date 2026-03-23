# 🚀 البدء السريع - تطبيق لوحة الشرف

## خطوات البدء في 5 دقائق

### 1️⃣ تثبيت Node.js
إذا لم يكن مثبتاً:
- حمّل من: https://nodejs.org/
- اختر النسخة LTS

### 2️⃣ تثبيت المكتبات
```powershell
npm install
```

### 3️⃣ إعداد Firebase
1. اذهب إلى: https://console.firebase.google.com
2. أنشئ مشروع جديد
3. فعّل **Firestore Database** (test mode)
4. فعّل **Storage** (test mode)
5. أنشئ تطبيق ويب وانسخ البيانات
6. افتح `src/config/firebase.ts` والصق بياناتك:

```typescript
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_PROJECT.firebaseapp.com",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_PROJECT.appspot.com",
  messagingSenderId: "YOUR_SENDER_ID",
  appId: "YOUR_APP_ID"
};
```

### 4️⃣ تشغيل التطبيق
```powershell
npm run dev
```

افتح: http://localhost:5173

### 5️⃣ النشر على Netlify

#### أ) بناء المشروع
```powershell
npm run build
```

#### ب) النشر
1. اذهب إلى: https://app.netlify.com
2. اسحب مجلد `dist` وأفلته في المربع
3. ✅ موقعك جاهز!

---

## 📚 للمزيد من التفاصيل
اقرأ ملف [SETUP-GUIDE.md](./SETUP-GUIDE.md) للدليل الكامل.

---

## 🎯 الخطوات التالية

### في التطبيق:
1. اختر القسم (بنين/بنات)
2. أضف المعلمين وانسخ روابطهم
3. أضف الطلاب مع صورهم
4. اضبط أوقات العرض
5. افتح شاشة العرض على الشاشة الكبيرة
6. أرسل روابط المعلمين لهم

---

## ⚠️ ملاحظات مهمة

- ✅ جميع الأوقات بتوقيت مكة المكرمة (GMT+3)
- ✅ يعمل على جميع الأجهزة (جوال، تابلت، كمبيوتر)
- ✅ يدعم اللغتين العربية والإنجليزية
- ✅ رفع الصور من الجهاز أو التقاط مباشر بالكاميرا
- ✅ استيراد وتصدير Excel

---

## 🆘 مشكلة؟

### خطأ في Firebase؟
- تأكد من البيانات في `firebase.ts`
- تحقق من تفعيل Firestore و Storage

### التطبيق لا يعمل؟
```powershell
rm -r node_modules
npm install
npm run dev
```

### صور الطلاب لا تظهر؟
- تحقق من قواعد Storage في Firebase Console

---

**بارك الله فيكم!** 🌟
لأي استفسار، راجع `SETUP-GUIDE.md`
