# ⚡ ابدأ الآن في 3 خطوات!

## الخطوة 1: التثبيت (دقيقة واحدة)

### أ) تأكد من وجود Node.js
```powershell
node --version
```
إذا لم يظهر رقم النسخة، حمّل Node.js من: https://nodejs.org/

### ب) ثبّت المكتبات
```powershell
npm install
```

---

## الخطوة 2: إعداد Firebase (3 دقائق)

### أ) إنشاء المشروع
1. https://console.firebase.google.com
2. ➕ Add project
3. اكتب اسم المشروع
4. أكمل الخطوات

### ب) تفعيل Firestore
1. Build > Firestore Database
2. Create database
3. Start in **test mode** ✅
4. اختر المنطقة

### ج) تفعيل Storage
1. Build > Storage
2. Get started
3. Start in **test mode** ✅

### د) إنشاء Web App
1. Project Overview > ⚙️ Settings
2. Scroll down > Your apps
3. </> Web
4. Register app
5. **انسخ firebaseConfig** 📋

### هـ) تحديث الكود
افتح: `src/config/firebase.ts`

استبدل:
```typescript
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",           // ← ضع بياناتك هنا
  authDomain: "YOUR_AUTH_DOMAIN",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_STORAGE_BUCKET",
  messagingSenderId: "YOUR_SENDER_ID",
  appId: "YOUR_APP_ID"
};
```

---

## الخطوة 3: التشغيل (10 ثواني)

```powershell
npm run dev
```

افتح: http://localhost:5173

✅ **يعمل!**

---

## 🚀 النشر (اختياري)

### بناء المشروع
```powershell
npm run build
```

### النشر على Netlify
1. https://app.netlify.com
2. Drag & drop مجلد `dist`
3. ✅ موقعك حي!

---

## 📚 للمزيد

- **دليل شامل**: اقرأ `SETUP-GUIDE.md`
- **كل المميزات**: اقرأ `FEATURES-LIST.md`
- **مشكلة؟**: اقرأ قسم "حل المشاكل" في `SETUP-GUIDE.md`

---

**بالتوفيق!** 🎉
