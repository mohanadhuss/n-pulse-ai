# N-Pulse AI 🛰️

منصة ذكية لاستقبال بلاغات المواطنين وتحليلها وتوجيهها آلياً — مبنية على **n8n** + **OpenAI** + **Pinecone (RAG)** + **Supabase** + **Google Sheets/Gmail**.

A citizen-report intake and triage system for neighborhood issues (**N-Pulse AI**), built as modular **n8n** workflows with an AI classification agent backed by a Pinecone RAG knowledge base.

---

## ✨ المزايا الرئيسية

| الميزة | الوصف |
|---|---|
| 📝 استقبال البلاغات | نموذج عام (n8n Form) يستقبل بيانات المواطن وصورة اختيارية |
| 🧠 تصنيف بالذكاء الاصطناعي | AI Agent يحدد القسم، الأولوية، والفئة معتمداً على قاعدة معرفة RAG |
| 🆔 رقم تتبع فريد | توليد `tracking_id` تلقائياً لكل بلاغ |
| ☁️ تخزين | Supabase (صفوف + صور) + نسخة احتياطية على Google Sheets |
| 📧 إشعارات | إيميل تأكيد للمواطن + إشعار فوري لموظف القسم المختص |
| 👷 بوابة الموظفين | Webhook آمن (JWT) لتحديث حالة البلاغ من بوابة الموظفين |
| 📚 قاعدة معرفة RAG | 5 مستندات إرشادية + ووركفلو ingestion يرفعها إلى Pinecone |

---

## 🗂️ هيكل المشروع

```
n-pulse-ai/
├── workflows/
│   ├── 01-citizen-report.json       # استقبال البلاغ + تصنيف AI + حفظ + إشعار
│   ├── 02-scrm.json                 # SCRM: تحديث البلاغ من بوابة الموظفين
│   ├── 03-new-report-alert.json     # إشعار الموظف ببلاغ جديد
│   └── 04-knowledge-ingestion.json  # رفع قاعدة المعرفة إلى Pinecone
├── knowledge-base/                  # مستندات RAG (Markdown)
│   ├── 01_roads_public_works.md
│   ├── 02_electricity_energy.md
│   ├── 03_water_wastewater.md
│   ├── 04_cleanliness_waste.md
│   └── 05_public_safety.md
└── docs/
    └── setup.md                     # خطوات التركيب والتهيئة
```

---

## 🔄 مسار البلاغ (End-to-End)

```
المواطن
  │  (نموذج الويب)
  ▼
01 Citizen Report ──► AI Agent (RAG) ──► التصنيف/الأولوية
  │                                        │
  ├─► Supabase (reports + images)          │
  ├─► Google Sheets (backup)                │
  ├─► إيميل تأكيد للمواطن ◄─────────────────┘
  └─► Webhook → 03 New Report Alert ──► إشعار الموظف
                                                │
                                                ▼
                                     بوابة الموظف (JWT)
                                                │
                                                ▼
                                        02 SCRM (تحديث الحالة)
                                                │
                                                ├─► Supabase update
                                                ├─► Google Sheets update
                                                └─► إيميل رد للمواطن
```

---

## ⚙️ الووركفلوز

### 1️⃣ `01-citizen-report.json` — استقبال البلاغ
- **Trigger:** n8n Form (`N-Pulse AI – Neighborhood Issue Reporting Portal`)
- التحقق من البيانات وتوليد رقم تتبع
- AI Agent + OpenAI + Pinecone Vector Store + Embeddings
- رفع الصورة إلى Supabase Storage
- حفظ في Supabase و Google Sheets، وإرسال إيميل تأكيد

### 2️⃣ `02-scrm.json` — تحديث البلاغات (بوابة الموظفين)
- **Endpoint:** `POST /webhook/employee-report-update`
- المصادقة عبر Supabase JWT في `Authorization`
- التحقق من صلاحية القسم، وصحة الحالة/الرد
- أكواد الاستجابة: `200 / 400 / 401 / 403 / 404`
- إيميل رد للمواطن + تحديث النسخة الاحتياطية في Sheets

### 3️⃣ `03-new-report-alert.json` — إشعار موظف
- **Endpoint:** `POST /webhook/new-report`
- جلب بيانات الموظف المسؤول من Supabase
- إرسال إيميل HTML منسّق (RTL) يحتوي تفاصيل البلاغ
- استدعاء Launcher محمي بـ `X-Launcher-Token`

### 4️⃣ `04-knowledge-ingestion.json` — حقن قاعدة المعرفة
- قراءة ملفات Google Drive → استخراج النص → تقسيم (Recursive Splitter)
- Embeddings (OpenAI) → رفع إلى Pinecone

---

## 🚀 التشغيل السريع

1. نزّل n8n (محلياً أو على سيرفر).
2. استورد ملف JSON من مجلد `workflows/` عبر **Import from File**.
3. أنشئ الـ Credentials المطلوبة (OpenAI, Pinecone, Supabase, Google, Gmail).
4. استبدل الـ placeholders في كل ووركفلو بقيمك الحقيقية.
5. شغّل `04` مرة واحدة لرفع قاعدة المعرفة، ثم فعّل `01` و`02` و`03`.

التفاصيل الكاملة في [`docs/setup.md`](docs/setup.md).

---

## 🔐 ملاحظة أمنية

جميع القيم الحساسة في هذا الريبو **مُستبدلة بـ placeholders** (روابط Supabase، المفاتيح، التوكنات، معرّفات Sheets/Drive).
لا ترفع مفاتيح حقيقية إلى Git — استخدم Credentials داخل n8n أو متغيرات بيئة.

Placeholders المستخدمة:

| Placeholder | الاستخدام |
|---|---|
| `YOUR-PROJECT.supabase.co` | رابط مشروع Supabase |
| `YOUR_SUPABASE_PUBLISHABLE_KEY` | مفتاح Supabase العام |
| `YOUR_LAUNCHER_TOKEN` | توكن خدمة الإشعارات (Launcher) |
| `YOUR-TUNNEL.trycloudflare.com` | رابط النفق للخدمة المحلية |
| `YOUR_GOOGLE_SHEET_ID` | معرّف Google Sheet |
| `YOUR_DRIVE_FOLDER_ID` | معرّف مجلد Google Drive |

---

## 🧰 التقنيات

![n8n](https://img.shields.io/badge/n8n-workflow-EA4B71?logo=n8n&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-GPT-412991?logo=openai&logoColor=white)
![Pinecone](https://img.shields.io/badge/Pinecone-vector%20DB-000000)
![Supabase](https://img.shields.io/badge/Supabase-database%20%26%20storage-3ECF8E?logo=supabase&logoColor=white)
![Google](https://img.shields.io/badge/Google-Sheets%20%7C%20Gmail%20%7C%20Drive-4285F4?logo=google&logoColor=white)

## 📄 الترخيص

هذا المشروع متاح تحت رخصة MIT.
