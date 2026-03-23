# تعليمات رفع قواعد Firebase

## الطريقة 1: من Firebase Console (الأسهل)

### قواعد Firestore
1. اذهب إلى Firebase Console
2. Build → Firestore Database
3. اختر تبويب "Rules"
4. استبدل القواعد بهذا:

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

5. اضغط "Publish"

### قواعد Storage
1. Build → Storage
2. اختر تبويب "Rules"
3. استبدل القواعد بهذا:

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

4. اضغط "Publish"

---

## الطريقة 2: باستخدام Firebase CLI (متقدم)

إذا أردت استخدام CLI:

### 1. تثبيت Firebase CLI
```powershell
npm install -g firebase-tools
```

### 2. تسجيل الدخول
```powershell
firebase login
```

### 3. ربط المشروع
```powershell
firebase init
```
- اختر Firestore و Storage
- اختر المشروع الذي أنشأته

### 4. رفع القواعد
```powershell
firebase deploy --only firestore:rules
firebase deploy --only storage:rules
```

---

## ⚠️ تنبيه أمني مهم

القواعد الحالية تسمح للجميع بالقراءة والكتابة (للتطوير).

في بيئة الإنتاج النهائية، يجب تحديث القواعد لتكون أكثر صرامة!

---

## ✅ بعد الانتهاء

التطبيق جاهز الآن للعمل!

جرّب:
```powershell
npm run dev
```

والأوamر: http://localhost:5173
