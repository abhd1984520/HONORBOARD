# 📁 هيكل المشروع الكامل

```
HONOR-BOARD/
│
├── 📚 الوثائق والتعليمات
│   ├── README.md                    # نظرة عامة على المشروع
│   ├── QUICK-START.md              # دليل البدء السريع (5 دقائق)
│   ├── SETUP-GUIDE.md              # دليل الإعداد الشامل
│   ├── FEATURES-LIST.md            # قائمة المميزات الكاملة
│   └── EXCEL-IMPORT-GUIDE.md       # دليل استيراد Excel
│
├── ⚙️ ملفات الإعداد
│   ├── package.json                # المكتبات والسكريبتات
│   ├── tsconfig.json               # إعدادات TypeScript
│   ├── tsconfig.node.json          # إعدادات TypeScript للـ Node
│   ├── vite.config.ts              # إعدادات Vite
│   ├── tailwind.config.js          # إعدادات Tailwind CSS
│   ├── postcss.config.js           # إعدادات PostCSS
│   ├── .gitignore                  # ملفات Git المستبعدة
│   └── index.html                  # صفحة HTML الرئيسية
│
├── 🔥 Firebase
│   ├── firebase.json               # إعدادات Firebase
│   ├── firestore.rules             # قواعد أمان Firestore
│   ├── firestore.indexes.json      # فهارس Firestore
│   └── storage.rules               # قواعد أمان Storage
│
├── 🌐 Netlify
│   └── netlify.toml                # إعدادات Netlify
│
└── 📂 src/
    │
    ├── 🎯 الملفات الرئيسية
    │   ├── main.tsx                # نقطة الدخول
    │   ├── App.tsx                 # المكون الرئيسي + Routing
    │   └── index.css               # الأنماط العامة
    │
    ├── 📄 الصفحات (pages/)
    │   ├── WelcomePage.tsx         # صفحة الترحيب (اختيار القسم)
    │   ├── AdminPage.tsx           # لوحة المسؤول
    │   ├── TeacherPage.tsx         # صفحة المعلم
    │   └── DisplayPage.tsx         # شاشة العرض
    │
    ├── 🧩 المكونات (components/)
    │   └── admin/
    │       ├── TeachersManagement.tsx      # إدارة المعلمين
    │       ├── StudentsManagement.tsx      # إدارة الطلاب
    │       ├── SelectionsView.tsx          # عرض الاختيارات
    │       ├── DisplayTimesSettings.tsx    # أوقات العرض
    │       └── RecordsLog.tsx              # السجل والتقارير
    │
    ├── 🔧 الخدمات (services/)
    │   ├── teacherService.ts       # خدمات المعلمين
    │   ├── studentService.ts       # خدمات الطلاب
    │   ├── selectionService.ts     # خدمات الاختيارات
    │   └── displayTimeService.ts   # خدمات الأوقات
    │
    ├── ⚙️ الإعدادات (config/)
    │   └── firebase.ts             # إعدادات Firebase
    │
    ├── 🌍 الترجمة (locales/)
    │   ├── i18n.ts                 # إعداد i18next
    │   ├── ar.ts                   # الترجمة العربية
    │   └── en.ts                   # الترجمة الإنجليزية
    │
    ├── 📝 الأنواع (types/)
    │   └── index.ts                # TypeScript Types
    │
    └── 🛠️ الأدوات (utils/)
        └── timeUtils.ts            # دوال التاريخ والوقت
```

---

## 📊 إحصائيات المشروع

### الملفات
- **إجمالي الملفات**: 39 ملف
- **ملفات TypeScript/TSX**: 23 ملف
- **ملفات التوثيق**: 5 ملفات
- **ملفات الإعداد**: 11 ملف

### الكود
- **الصفحات**: 4 صفحات
- **المكونات**: 5 مكونات إدارية
- **الخدمات**: 4 خدمات Firebase
- **اللغات**: 2 (عربي + إنجليزي)

### الوظائف
- **CRUD للمعلمين**: 4 عمليات
- **CRUD للطلاب**: 4 عمليات
- **CRUD للاختيارات**: 3 عمليات
- **رفع وحذف الصور**: Storage
- **تصدير واستيراد**: Excel

---

## 🎯 الملفات الأساسية للتعديل

### 1. إعدادات Firebase
📁 `src/config/firebase.ts`
- ضع بيانات Firebase الخاصة بك هنا

### 2. الترجمة
📁 `src/locales/ar.ts` - العربية
📁 `src/locales/en.ts` - الإنجليزية
- أضف أو عدّل النصوص

### 3. الألوان والتصميم
📁 `tailwind.config.js`
- عدّل الألوان والرسوم المتحركة

### 4. قواعد الأمان
📁 `firestore.rules`
📁 `storage.rules`
- مهمة للأمان في Production

---

## 🚀 الأوامر المهمة

### التطوير
```bash
npm run dev          # تشغيل الخادم المحلي
```

### البناء
```bash
npm run build        # بناء للإنتاج
npm run preview      # معاينة البناء
```

### Firebase
```bash
firebase deploy --only firestore:rules    # رفع قواعد Firestore
firebase deploy --only storage:rules      # رفع قواعد Storage
firebase deploy --only hosting            # رفع الموقع
```

### Netlify
```bash
netlify deploy --prod    # نشر على Netlify
```

---

## 📦 المكتبات المستخدمة

### Core
- **React 18** - مكتبة الواجهات
- **TypeScript** - للكتابة الآمنة
- **Vite** - أداة البناء السريعة

### Styling
- **Tailwind CSS** - الأنماط
- **Framer Motion** - الرسوم المتحركة

### Backend
- **Firebase** - قاعدة البيانات والتخزين
  - Firestore Database
  - Storage
  - Real-time listeners

### Routing
- **React Router DOM** - التنقل بين الصفحات

### i18n
- **i18next** - الترجمة
- **react-i18next** - ربط مع React

### Utilities
- **date-fns** - معالجة التواريخ
- **date-fns-tz** - المناطق الزمنية
- **XLSX** - تصدير واستيراد Excel
- **nanoid** - إنشاء IDs فريدة

---

## 🔐 الأمان

### قواعد Firestore
```javascript
// كل المستخدمين يمكنهم القراءة والكتابة
// ⚠️ في Production، ضع قواعد أكثر صرامة
allow read, write: if true;
```

### قواعد Storage
```javascript
// كل المستخدمين يمكنهم رفع وقراءة الصور
// ⚠️ في Production، ضع حدود للحجم ونوع الملف
allow read, write: if true;
```

**تنبيه**: القواعد الحالية للتطوير فقط. قبل النشر النهائي، راجع قواعد الأمان!

---

## 📱 الصفحات والروابط

### للمستخدمين
- `/` - الصفحة الرئيسية (اختيار القسم)
- `/admin/boys` - لوحة مسؤول البنين
- `/admin/girls` - لوحة مسؤول البنات
- `/teacher/{linkId}` - صفحة المعلم
- `/display/boys` - شاشة عرض البنين
- `/display/girls` - شاشة عرض البنات

### مثال روابط
```
https://your-site.netlify.app/
https://your-site.netlify.app/admin/boys
https://your-site.netlify.app/teacher/abc123xyz
https://your-site.netlify.app/display/boys
```

---

## 💾 قاعدة البيانات (Firestore)

### Collections
1. **teachers**
   - name, period, department, linkId, createdAt

2. **students**
   - studentNumber, name, period, department, photoURL, createdAt

3. **selections**
   - teacherId, teacherName, studentId, studentName, studentNumber,
     studentPhotoURL, period, department, date, timestamp

4. **displayTimes**
   - period, department, fromHour, toHour

### Storage
- `students/{department}/{timestamp}_{filename}`

---

## 🎨 الثيمات والألوان

### البنين
- Primary: Blue (from-blue-500 to-blue-700)
- Gradient: من الأزرق الفاتح إلى الداكن

### البنات
- Primary: Pink (from-pink-500 to-pink-700)
- Gradient: من الوردي الفاتح إلى الداكن

### ألوان عامة
- Success: Green
- Warning: Yellow
- Error: Red
- Info: Purple

---

## ✅ تم التطوير بعناية

✨ جميع المتطلبات منفذة
✨ كود نظيف ومنظم
✨ توثيق شامل
✨ جاهز للاستخدام الفوري

**بارك الله فيكم!** 🌟
