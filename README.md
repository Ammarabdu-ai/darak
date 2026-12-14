# darak

واجهة أولية عملية لمنصة darak العقارية، متصلة بمشروع Supabase الحالي.

## النشر
يمكن نشر هذا المستودع مباشرة على Vercel كـ Static Site:
- Framework Preset: Other
- Build Command: اتركه فارغًا
- Output Directory: `.`

## ملاحظات
- يستخدم جدول `public.properties` الحالي وStorage bucket باسم `property-images`.
- يستخدم Supabase Publishable key في المتصفح، وليس service_role.
- يجب أن تكون سياسات RLS في جدول properties وstorage.objects مضبوطة كما في مشروع Supabase.
- مسار الصور يكون `<user-id>/<filename>` حتى تطابق سياسات ملكية الصور.
- تسجيل الحساب قد يتطلب تأكيد البريد الإلكتروني حسب إعدادات Supabase Auth.
- قبل الإطلاق العام، اختبر التسجيل والنشر والرفع والتعديل والحذف من حسابين مختلفين.
