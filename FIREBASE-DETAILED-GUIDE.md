# 🔥 دليل Firebase المصور - للمبتدئين

## 📍 الخطوات بالتفصيل الممل

---

## 1️⃣ إنشاء المشروع

### الخطوة 1.1: فتح Firebase Console
```
🌐 https://console.firebase.google.com
```

**ما ستراه:**
- إذا كان لديك مشاريع سابقة: ستراها في الصفحة الرئيسية
- إذا لم يكن لديك: زر كبير "Create a project"

### الخطوة 1.2: إضافة مشروع
```
اضغط على: [➕ Add project]
```

**النافذة الأولى - اسم المشروع:**
```
Project name: honor-board
              ↓
           [Continue]
```

**النافذة الثانية - Google Analytics:**
```
☑ Enable Google Analytics (اختياري)
   يمكنك إلغاء التحديد إذا لا تريد
              ↓
           [Continue]
```

**النافذة الثالثة (إذا اخترت Analytics):**
```
Analytics account: Default Account for Firebase
              ↓
      [Create project]
```

**انتظر...**
```
🔄 Creating your project...
   (10-20 ثانية)
```

**النتيجة:**
```
✅ Your new project is ready!
         ↓
     [Continue]
```

---

## 2️⃣ تفعيل Firestore Database

### الخطوة 2.1: فتح Firestore
```
القائمة الجانبية:
┌─────────────────────┐
│ 🏗️ Build           │
│   ├─ Authentication│
│   ├─ Firestore Database ← اضغط هنا
│   ├─ Storage        │
│   └─ ...            │
└─────────────────────┘
```

### الخطوة 2.2: إنشاء قاعدة البيانات
**ستظهر صفحة:**
```
Cloud Firestore

Get started by adding 
your first collection

    [Create database]  ← اضغط هنا
```

### الخطوة 2.3: اختيار الوضع
**نافذة منبثقة:**
```
Start in production mode
  ○ Production mode (قواعد صارمة)
  ● Test mode        ← اختر هذا ✅

⚠️ Test mode: Anyone can read and write
   (مناسب للبداية، سنغيره لاحقاً)

         [Next]
```

### الخطوة 2.4: اختيار المنطقة
**نافذة Location:**
```
Cloud Firestore location

🌍 Select location:
   [🔽] eur3 (europe-west)  ← اختر الأقرب لك
   
📌 Available locations:
   - nam5 (us-central)
   - eur3 (europe-west)  ← الأفضل للشرق الأوسط
   - asia-south1 (Mumbai)
   - asia-southeast1 (Singapore)

⚠️ Location cannot be changed later!

         [Enable]  ← اضغط
```

**انتظر...**
```
🔄 Provisioning Cloud Firestore...
   (20-30 ثانية)
```

**النتيجة:**
```
✅ Firestore Database created!

   Data    Rules    Indexes    Usage
   ────────────────────────────────
   
   Start collection  ← ستظهر هذه الصفحة
```

---

## 3️⃣ تفعيل Storage

### الخطوة 3.1: فتح Storage
```
القائمة الجانبية:
┌─────────────────────┐
│ 🏗️ Build           │
│   ├─ Firestore Database │
│   ├─ Storage ← اضغط هنا
│   └─ ...            │
└─────────────────────┘
```

### الخطوة 3.2: البدء
**ستظهر صفحة:**
```
Cloud Storage

Store and retrieve user-generated
content like photos and videos

    [Get started]  ← اضغط هنا
```

### الخطوة 3.3: قواعد الأمان
**نافذة منبثقة:**
```
Set up Cloud Storage

Start in production mode
  ○ Production mode
  ● Test mode  ← اختر هذا ✅

         [Next]
```

### الخطوة 3.4: المنطقة
```
Set a location for Cloud Storage

📌 [🔽] eur3 (europe-west)
   (نفس المنطقة التي اخترتها في Firestore)

         [Done]  ← اضغط
```

**انتظر...**
```
🔄 Setting up Cloud Storage...
   (10-15 ثانية)
```

**النتيجة:**
```
✅ Cloud Storage ready!

   Files    Rules    Usage
   ──────────────────────
   
   (لا يوجد ملفات بعد)
```

---

## 4️⃣ إنشاء Web App

### الخطوة 4.1: إعدادات المشروع
```
أعلى الصفحة:
┌──────────────────────┐
│ ⚙️ Project Overview │ ← اضغط على الترس ⚙️
└──────────────────────┘

أو:

القائمة الجانبية (في الأعلى):
┌──────────────────────┐
│ 🏠 Project Overview  │
│ ⚙️ Project settings  │ ← اضغط هنا
└──────────────────────┘
```

### الخطوة 4.2: التطبيقات
**في صفحة Settings:**
```
General   Users   Integrations   Service accounts
───────────────────────────────────────────────

Your apps

┌────────────────────────────────────┐
│                                    │
│  No apps in your project yet       │
│                                    │
│  📱 iOS   🌐 Web   🤖 Android     │
│    └─────────┘                     │
│       ↑                            │
│   اضغط على Web (</>) ✅          │
│                                    │
└────────────────────────────────────┘
```

### الخطوة 4.3: تسجيل التطبيق
**نافذة Register app:**
```
Add Firebase to your web app

App nickname: [Honor Board Web]
              └─ اكتب اسم مناسب

☐ Also set up Firebase Hosting
  (لا تختره الآن، سنستخدم Netlify)

      [Register app]  ← اضغط
```

### الخطوة 4.4: نسخ البيانات ⚠️ **مهم جداً!**
**ستظهر نافذة Add Firebase SDK:**
```javascript
// Import the functions you need from the SDKs you need
import { initializeApp } from "firebase/app";
import { getAnalytics } from "firebase/analytics";

// Your web app's Firebase configuration
const firebaseConfig = {
  apiKey: "AIzaSyAbc123Xyz789...",          ← انسخ
  authDomain: "honor-board-abc123.firebaseapp.com", ← انسخ
  projectId: "honor-board-abc123",          ← انسخ
  storageBucket: "honor-board-abc123.appspot.com", ← انسخ
  messagingSenderId: "123456789012",        ← انسخ
  appId: "1:123456789012:web:abc123"        ← انسخ
};

// Initialize Firebase
const app = initializeApp(firebaseConfig);
const analytics = getAnalytics(app);
```

**📋 انسخ فقط الجزء داخل `firebaseConfig`:**
```javascript
{
  apiKey: "AIzaSy...",
  authDomain: "honor-board-xyz.firebaseapp.com",
  projectId: "honor-board-xyz",
  storageBucket: "honor-board-xyz.appspot.com",
  messagingSenderId: "123456789012",
  appId: "1:123456789012:web:abc123"
}
```

**احفظها في مكان آمن!** (Notepad، Word، إلخ)

---

## 5️⃣ وضع البيانات في الكود

### افتح الملف
```
📁 المشروع
  └─ 📁 src
      └─ 📁 config
          └─ 📄 firebase.ts  ← افتح هذا الملف
```

### قبل التعديل:
```typescript
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",           ← استبدل
  authDomain: "YOUR_AUTH_DOMAIN",   ← استبدل
  projectId: "YOUR_PROJECT_ID",     ← استبدل
  storageBucket: "YOUR_STORAGE_BUCKET", ← استبدل
  messagingSenderId: "YOUR_MESSAGING_SENDER_ID", ← استبدل
  appId: "YOUR_APP_ID"              ← استبدل
};
```

### بعد التعديل (مثال):
```typescript
const firebaseConfig = {
  apiKey: "AIzaSyAbc123Xyz789...",
  authDomain: "honor-board-abc123.firebaseapp.com",
  projectId: "honor-board-abc123",
  storageBucket: "honor-board-abc123.appspot.com",
  messagingSenderId: "123456789012",
  appId: "1:123456789012:web:abc123"
};
```

**احفظ الملف!** (Ctrl+S)

---

## 6️⃣ تحديث قواعد الأمان

### لـ Firestore

**في Firebase Console:**
```
Build → Firestore Database → Rules

ستجد محرر النصوص:

┌─────────────────────────────────┐
│ rules_version = '2';            │
│ service cloud.firestore {       │
│   match /databases/{database}/..│
│                                 │
│   [Edit]                        │
└─────────────────────────────────┘
```

**استبدل كل المحتوى بهذا:**
```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /teachers/{teacherId} {
      allow read, write: if true;
    }
    
    match /students/{studentId} {
      allow read, write: if true;
    }
    
    match /selections/{selectionId} {
      allow read, write: if true;
    }
    
    match /displayTimes/{timeId} {
      allow read, write: if true;
    }
  }
}
```

**اضغط:** `[Publish]` ← في الأعلى

### لـ Storage

**في Firebase Console:**
```
Build → Storage → Rules

ستجد محرر النصوص
```

**استبدل بهذا:**
```javascript
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /students/{allPaths=**} {
      allow read: if true;
      allow write: if true;
    }
  }
}
```

**اضغط:** `[Publish]`

---

## ✅ التحقق من الإعداد

### اختبار الاتصال

في PowerShell:
```powershell
npm run dev
```

**افتح المتصفح:**
```
http://localhost:5173
```

**اضغط F12** لفتح Console

**إذا لم تظهر أخطاء حمراء = نجح الإعداد!** ✅

**إذا ظهرت أخطاء:**
```
❌ Firebase: Error (auth/invalid-api-key)
   → تحقق من apiKey

❌ Firebase: Error (app/invalid-credential)
   → تحقق من جميع البيانات

❌ FirebaseError: Missing or insufficient permissions
   → تحقق من قواعد الأمان
```

---

## 🎉 تم الإعداد بنجاح!

الآن يمكنك:
- ✅ إضافة معلمين
- ✅ إضافة طلاب
- ✅ رفع صور
- ✅ اختيار طلاب
- ✅ عرض في شاشة العرض

---

## 📞 دعم إضافي

### إذا واجهت مشكلة:

1. **راجع الخطوات مرة أخرى**
2. **تحقق من Console المتصفح** (F12)
3. **تأكد من:**
   - ✅ Firestore مُفعّل
   - ✅ Storage مُفعّل
   - ✅ البيانات صحيحة في `firebase.ts`
   - ✅ قواعد الأمان منشورة

---

**بالتوفيق!** 🚀
