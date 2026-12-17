إعداد موقع دوري مجمع الفتح التعليمي
===================================

محتويات المشروع
- index.html: هيكل الموقع.
- style.css: التصميم.
- script.js: إدارة الفرق والجداول والنتائج والحفظ.
- hero-league.jpg: صورة الشريط العلوي.

مهم قبل النشر
-------------
النسخة المرفقة لا تحتوي على بيانات مباريات فعلية. الجداول تبدأ بعدد الصفوف المحدد لكل فريق، وتُترك بيانات المنافس والتاريخ والوقت والنتائج فارغة حتى تُدخل البيانات الأصلية.

تحديد الفائز تلقائيًا
---------------------
اكتب النتيجة بالشكل 0/1 أو 2/0 أو 2-0 أو 2:0.
- الرقم الأول للفريق الموجود في عمود «الفريق الأول».
- الرقم الثاني للفريق الموجود في عمود «الفريق الثاني».
- يفوز الفريق الأول إذا كان رقمه أكبر، والثاني إذا كان رقمه أكبر.
- التعادل لا يلوّن أي فريق.
- عمود «الفائز» يُملأ تلقائيًا ولا يحتاج إلى إدخال يدوي.

إعداد قاعدة البيانات السحابية وتسجيل دخول الإدارة (Supabase)
-----------------------------------------------------------
1) أنشئ مشروعًا في https://supabase.com/ .
2) من إعدادات المشروع انسخ Project URL و anon/public key.
3) افتح script.js واستبدل القيمتين:
   SUPABASE_URL = "YOUR_SUPABASE_PROJECT_URL"
   SUPABASE_ANON_KEY = "YOUR_SUPABASE_ANON_KEY"
   لا تضع service_role key في ملفات الموقع إطلاقًا.
4) أنشئ مستخدم الإدارة من Authentication > Users (بريد إلكتروني وكلمة مرور قوية).
5) انسخ UUID الخاص بمستخدم الإدارة من صفحة المستخدمين.
6) افتح SQL Editor وشغّل التالي بعد استبدال ADMIN_USER_UUID بمعرّف مستخدم الإدارة:

create table if not exists public.league_state (
  id bigint primary key,
  data jsonb not null,
  updated_at timestamptz not null default now()
);

alter table public.league_state enable row level security;

drop policy if exists "Public can read league" on public.league_state;
create policy "Public can read league"
on public.league_state for select
to anon, authenticated using (true);

drop policy if exists "Only league admin can update" on public.league_state;
create policy "Only league admin can update"
on public.league_state for update
to authenticated
using (auth.uid() = 'ADMIN_USER_UUID'::uuid)
with check (auth.uid() = 'ADMIN_USER_UUID'::uuid);

with cols as (
  select '[{"key":"team","label":"الفريق الأول"},{"key":"opponent","label":"الفريق الثاني"},{"key":"date","label":"التاريخ"},{"key":"time","label":"الوقت"},{"key":"score","label":"النتيجة"},{"key":"winner","label":"الفائز"}]'::jsonb as value
), seed as (
  select jsonb_build_object(
    'elite', jsonb_build_object('columns', cols.value, 'matches', (select jsonb_agg(jsonb_build_object('team','نخبة الفتح (U15)','opponent','','date','','time','','score','','winner','')) from generate_series(1,12))),
    'champions', jsonb_build_object('columns', cols.value, 'matches', (select jsonb_agg(jsonb_build_object('team','أبطال الفتح (U13)','opponent','','date','','time','','score','','winner','')) from generate_series(1,12))),
    'cubs1', jsonb_build_object('columns', cols.value, 'matches', (select jsonb_agg(jsonb_build_object('team','أشبال الفتح 1 (U12)','opponent','','date','','time','','score','','winner','')) from generate_series(1,12))),
    'cubs2', jsonb_build_object('columns', cols.value, 'matches', (select jsonb_agg(jsonb_build_object('team','أشبال الفتح 2 (U12)','opponent','','date','','time','','score','','winner','')) from generate_series(1,9)))
  ) as value from cols
)
insert into public.league_state (id, data)
select 1, seed.value from seed
on conflict (id) do nothing;

7) فعّل Realtime لجدول league_state من إعدادات Database > Replication إن لم يكن مفعّلًا.
8) ارفع محتويات مجلد league_redesign إلى مستودع GitHub، ثم فعّل GitHub Pages.
9) افتح الموقع، وسجّل الدخول ببريد الإدارة وكلمة المرور التي أنشأتها في Supabase Authentication.

ملاحظات أمنية
-------------
- لا توجد كلمة مرور إدارة ثابتة داخل JavaScript.
- التحقق من صلاحية التعديل يتم في قاعدة البيانات عبر Row Level Security، وليس بمجرد إخفاء أزرار الموقع.
- القراءة متاحة للزوار، والكتابة والتعديل محصوران بمعرّف مستخدم الإدارة المحدد في سياسة SQL.
- لا تشارك مفاتيح service_role أو بيانات دخول الإدارة.
- قبل استيراد أي نسخة بيانات، احتفظ بنسخة احتياطية من البيانات الحالية.

النسخة الحالية تعمل محليًا فورًا. المزامنة السحابية وتسجيل الدخول لن يبدآ إلا بعد إكمال إعداد Supabase أعلاه ووضع بيانات المشروع الصحيحة.


ملاحظة حول تسجيل الدخول برمز القفل فقط
-------------------------------------
تم جعل نافذة الدخول تطلب رمزًا فقط كما في النسخة السابقة، دون بريد إلكتروني. الرمز الحالي محفوظ في script.js باسم ADMIN_PASSWORD.
تنبيه أمني مهم: هذا النوع من التحقق داخل JavaScript هو بوابة واجهة شكلية؛ يمكن لأي شخص لديه خبرة تقنية استخراج الرمز أو تجاوزها. لذلك لا يصلح لحماية الكتابة في قاعدة بيانات مشتركة. في هذه النسخة تحفظ التعديلات محليًا على الجهاز، ولا تدّعي مزامنتها سحابيًا. لمزامنة آمنة بين جميع الزوار مع بقاء الدخول برمز فقط، يلزم وسيط خادمي (مثل Edge Function) يتحقق من الرمز سرًا ولا يكشفه للمتصفح.
