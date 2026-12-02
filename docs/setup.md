# دليل التركيب والتهيئة — N-Pulse AI

هذا الدليل يشرح كيف تشغّل ووركفلوز N-Pulse AI من الصفر.

---

## 1. المتطلبات

| المتطلب | الغرض |
|---|---|
| n8n (v1.60+ مستحسن) | تشغيل الووركفلوز |
| حساب OpenAI + مفتاح API | التصنيف الذكي + Embeddings |
| حساب Pinecone + Index | قاعدة المعرفة (RAG) |
| مشروع Supabase | جداول `reports` و`employees` + Storage bucket |
| Google Cloud / OAuth | Sheets, Gmail, Drive |
| مخدم عام (اختياري) | لاستقبال Webhooks (أو نفق Cloudflare) |

---

## 2. الاستيراد

في n8n:

1. **Workflows → Add workflow → Import from File**
2. استورد الملفات بالترتيب من مجلد `workflows/`:
   - `04-knowledge-ingestion.json` (شغّله أولاً)
   - `01-citizen-report.json`
   - `02-scrm.json`
   - `03-new-report-alert.json`

---

## 3. الـ Credentials المطلوبة

أنشئ هذه الـ Credentials داخل n8n (وليس داخل ملفات JSON):

| Credential | تُستخدم في |
|---|---|
| **OpenAI API** | `01`, `04` — Chat Model + Embeddings |
| **Pinecone API** | `01`, `04` — Vector Store |
| **Supabase API** | `01`, `02`, `03` — جداول + Storage |
| **Google Sheets OAuth2** | `01`, `02` — النسخة الاحتياطية |
| **Gmail OAuth2** | `01`, `02`, `03` — الإشعارات |
| **Google Drive OAuth2** | `04` — قراءة ملفات قاعدة المعرفة |

---

## 4. استبدال الـ Placeholders

افتح كل ووركفلو واستبدل القيم التالية بقيمك الحقيقية:

| Placeholder | القيمة المطلوبة |
|---|---|
| `YOUR-PROJECT.supabase.co` | رابط مشروع Supabase |
| `YOUR_SUPABASE_PUBLISHABLE_KEY` | مفتاح Supabase (anon/publishable) |
| `YOUR_LAUNCHER_TOKEN` | توكن خدمة الإشعارات |
| `YOUR-TUNNEL.trycloudflare.com` | رابط النفق للخدمة المحلية |
| `YOUR_GOOGLE_SHEET_ID` | معرّف Google Sheet |
| `YOUR_DRIVE_FOLDER_ID` | معرّف مجلد Drive لقاعدة المعرفة |
| `YOUR-PORTAL.github.io` | أصل بوابة الموظفين (CORS) |

> 💡 الأفضل استخدام **متغيرات بيئة n8n** أو تعبيرات `{{ $env.MY_VAR }}` بدل كتابة القيم مباشرة.

---

## 5. قاعدة البيانات (Supabase)

### الجدول `reports`

الحقول المتوقعة (حسب الووركفلوز):

| الحقل | النوع |
|---|---|
| `tracking_id` | text (unique) |
| `citizen_name` | text |
| `phone_number` | text |
| `email` | text |
| `description` | text |
| `address` | text |
| `department` | text |
| `priority` | text |
| `category` | text |
| `status` | text (`new`, `in_progress`, `resolved`, …) |
| `issue_image_url` | text (nullable) |
| `employee_reply` | text (nullable) |
| `created_at` / `updated_at` | timestamptz |

### الجدول `employees`

| الحقل | النوع |
|---|---|
| `id` | uuid |
| `email` | text |
| `department` | text |
| `full_name` | text |

### Storage

- Bucket: `report-images` (public read أو signed URLs حسب سياستك)

---

## 6. قاعدة المعرفة (Pinecone)

1. أنشئ Index باسم `n-pulse-rag-classic-1` — **dimension = 1536** (متوافق مع `text-embedding-3-small`).
2. ارفع ملفات `knowledge-base/*.md` إلى مجلد Google Drive وضع معرّفه في `YOUR_DRIVE_FOLDER_ID`.
3. شغّل ووركفلو `04-knowledge-ingestion.json` مرة واحدة (زر **Execute workflow**).
4. تحقّق من ظهور المتجهات في Pinecone قبل تفعيل `01`.

---

## 7. الروابط (Endpoints)

| الووركفلو | المسار | الاستخدام |
|---|---|---|
| 01 | Form Trigger | `https://<n8n-host>/form/<form-id>` — رابط النموذج للمواطنين |
| 02 | `POST /webhook/employee-report-update` | من بوابة الموظفين |
| 03 | `POST /webhook/new-report` | يُستدعى بعد حفظ بلاغ جديد |

### المصادقة في `02`

- هيدر: `Authorization: Bearer <supabase_access_token>`
- يتم التحقق عبر `GET /auth/v1/user`
- أكواد الاستجابة: `200`, `400`, `401`, `403`, `404`

---

## 8. اختبار سريع

- [ ] استوردت كل الووركفلوز بدون أخطاء credentials
- [ ] `04` رفع المستندات إلى Pinecone
- [ ] نموذج `01` يُنشئ بلاغاً برقم تتبع
- [ ] الصورة تُرفع إلى Supabase Storage
- [ ] الصف يظهر في Supabase + Google Sheets
- [ ] وصل إيميل التأكيد للمواطن
- [ ] وصل إشعار الموظف من `03`
- [ ] `02` يحدّث الحالة ويُرجع `200`
- [ ] `02` يرجع `401/403/404` بالحالات غير الصحيحة

---

## 9. ملاحظات مهمة

- لا ترفع ملفات تحتوي مفاتيح حقيقية إلى Git.
- نفق `trycloudflare` مؤقت — للإنتاج استخدم نطاقاً ثابتاً.
- حدّد CORS في `02` على نطاق بوابتك فقط.
