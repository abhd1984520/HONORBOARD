# تطبيق لوحة الشرف - Honor Board

تطبيق ويب لإدارة وعرض لوحة الشرف لمدرسة تعليم القرآن الكريم

## المميزات الرئيسية

### ✨ المميزات المكتملة
- ✅ شاشة الترحيب مع اختيار القسم (بنين/بنات)
- ✅ لوحة المسؤول لإدارة المعلمين والطلاب
- ✅ صفحة خاصة لكل معلم مع رابط فريد
- ✅ شاشة عرض احترافية مع رسوم متحركة جميلة
- ✅ دعم اللغتين العربية والإنجليزية
- ✅ عرض تلقائي متنقل بين الطلاب (4 ثواني لكل طالب)
- ✅ عرض جماعي لجميع الطلاب (7 ثواني)
- ✅ توقيت مكة المكرمة (GMT+3)
- ✅ تصميم responsive يعمل على جميع الأجهزة

### 🔄 قيد التطوير
- ⏳ إدارة الطلاب الكاملة مع رفع الصور
- ⏳ عرض اختيارات المعلمين
- ⏳ إعدادات أوقات العرض
- ⏳ السجل والتقارير
- ⏳ تصدير البيانات إلى Excel
- ⏳ استيراد الطلاب من Excel

## التقنيات المستخدمة

- **Frontend**: React 18 + TypeScript
- **Build Tool**: Vite
- **Styling**: Tailwind CSS
- **Animations**: Framer Motion
- **Backend**: Firebase (Firestore + Storage)
- **Hosting**: Netlify
- **i18n**: react-i18next

## خطوات التثبيت والتشغيل

### 1. تثبيت Node.js
قم بتحميل وتثبيت Node.js من الموقع الرسمي:
https://nodejs.org/ (النسخة LTS)

### 2. تثبيت المكتبات
```bash
npm install
```

### 3. إعداد Firebase

#### أ) إنشاء مشروع Firebase
1. اذهب إلى https://console.firebase.google.com
2. أنشئ مشروع جديد أو استخدم مشروع موجود
3. قم بتفعيل Firestore Database
4. قم بتفعيل Storage
5. قم بإنشاء تطبيق Web وانسخ بيانات الإعدادات

#### ب) تحديث إعدادات Firebase
افتح ملف `src/config/firebase.ts` وضع بياناتك:

```typescript
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_AUTH_DOMAIN",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_STORAGE_BUCKET",
  messagingSenderId: "YOUR_MESSAGING_SENDER_ID",
  appId: "YOUR_APP_ID"
};
```

#### ج) رفع قواعد الأمان
```bash
firebase deploy --only firestore:rules
firebase deploy --only storage:rules
```

### 4. تشغيل التطبيق محلياً
```bash
npm run dev
```

سيعمل التطبيق على: http://localhost:5173

### 5. بناء التطبيق للنشر
```bash
npm run build
```

### 6. النشر على Netlify

#### الطريقة الأولى: من خلال الموقع
1. اذهب إلى https://app.netlify.com
2. اضغط "Add new site" > "Import an existing project"
3. اربط مع GitHub/GitLab
4. اختر المشروع
5. Build command: `npm run build`
6. Publish directory: `dist`

#### الطريقة الثانية: CLI
```bash
npm install -g netlify-cli
netlify login
netlify init
netlify deploy --prod
```

## هيكل المشروع

```
HONOR-BOARD/
├── src/
│   ├── components/
│   │   └── admin/          # مكونات لوحة المسؤول
│   ├── pages/              # صفحات التطبيق
│   ├── services/           # خدمات Firebase
│   ├── config/             # إعدادات Firebase
│   ├── locales/            # ملفات الترجمة
│   ├── types/              # TypeScript types
│   ├── utils/              # دوال مساعدة
│   ├── App.tsx
│   └── main.tsx
├── public/
├── firebase.json
├── netlify.toml
└── package.json
```

## الصفحات الرئيسية

### 1. صفحة الترحيب
- **المسار**: `/`
- **الوظيفة**: اختيار القسم (بنين أو بنات)

### 2. لوحة المسؤول
- **المسار**: `/admin/:department`
- **الوظيفة**: إدارة المعلمين، الطلاب، الإعدادات

### 3. صفحة المعلم
- **المسار**: `/teacher/:linkId`
- **الوظيفة**: اختيار الطالب المثالي لليوم

### 4. شاشة العرض
- **المسار**: `/display/:department`
- **الوظيفة**: عرض الطلاب المختارين

## الاستخدام

### للمسؤول
1. افتح الصفحة الرئيسية واختر القسم
2. أضف المعلمين وانسخ روابطهم
3. أضف الطلاب مع صورهم
4. اضبط أوقات العرض
5. افتح شاشة العرض على الشاشة الكبيرة

### للمعلم
1. افتح الرابط الخاص بك
2. اختر الطالب المثالي من القائمة
3. اضغط "حفظ وإرسال إلى شاشة العرض"
4. لن تستطيع التعديل إلا من خلال المسؤول

### شاشة العرض
- ستعرض الطلاب تلقائياً في الأوقات المحددة
- عرض فردي (4 ثواني لكل طالب)
- عرض جماعي (7 ثواني)
- التبديل بين العربية والإنجليزية تلقائياً

## ملاحظات مهمة

1. **التوقيت**: جميع الأوقات بتوقيت مكة المكرمة (GMT+3)
2. **الأمان**: تأكد من تحديث قواعد الأمان في Firebase قبل النشر
3. **الصور**: يفضل رفع صور بجودة متوسطة لتسريع التحميل
4. **المتصفح**: يعمل بشكل أفضل على Chrome/Edge/Safari الحديثة

## الدعم والمساعدة

لأي استفسارات أو مشاكل، يمكنك:
- مراجعة Firebase Console للأخطاء
- فحص console المتصفح للأخطاء
- التأكد من اتصال الإنترنت

## الترخيص

هذا المشروع تم تطويره خصيصاً لمدرسة تعليم القرآن الكريم.

---

بارك الله فيكم ونفع بكم 🌟
