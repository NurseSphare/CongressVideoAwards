# Congress Video Awards 2026

موقع مستقل للتصويت والترتيب المباشر. لا توجد أصوات تجريبية أو كلمة مرور مخزنة في ملفات الموقع.

## 1. إعداد Firebase

1. افتحي https://console.firebase.google.com/ وأنشئي مشروعًا جديدًا باسم CongressVideoAwards (أو أي اسم متاح).
2. في Project overview أضيفي Web app باستخدام علامة </>. لا يلزم Firebase Hosting.
3. انسخي قيم `firebaseConfig` من إعدادات التطبيق إلى ملف `firebase-config.js`، مع إبقاء `export const firebaseConfig =` في بدايته. لا تضعي service account key أو كلمة مرور في الملف.
4. من Build > Authentication > Get started > Sign-in method فعّلي Anonymous و Email/Password. من Users أضيفي حساب المنظم ببريد إلكتروني وكلمة مرور قوية، ثم انسخي UID الخاص به.
5. من Build > Firestore Database > Create database أنشئي قاعدة البيانات (Standard / production mode، إن ظهرت الخيارات).
6. في Firestore > Rules استبدلي القواعد الحالية بمحتوى `firestore.rules` بالكامل ثم Publish. استخدمي مشروعًا مستقلاً، ولا تستبدلي قواعد مشروع SpeakerPulse.
7. في Firestore > Data أنشئي Collection باسم `admins` ثم Document ID يساوي UID المنظم بالضبط. أضيفي field باسم `role` ونوع string وقيمة `organizer`. هذه الوثيقة تمنح الحساب صلاحية الإدارة. لا تستخدمي Auto-ID.
8. في Authentication > Settings > Authorized domains أضيفي نطاق GitHub Pages مثل `YOUR-USERNAME.github.io` إذا لم يكن موجودًا. لا تضيفي اسم المستودع أو https.

## 2. GitHub Pages

أنشئي repository جديدًا باسم `CongressVideoAwards`، وارفعي الملفات المستخرجة مباشرة إلى جذر المستودع (وليس مجلدًا داخليًا). من Settings > Pages اختاري Deploy from a branch ثم main و /(root) ثم Save. افتحي عنوان الموقع الذي يظهر بعد النشر. ملف .nojekyll اختياري لهذا الموقع الثابت.

## 3. التشغيل

- `?view=admin` : تسجيل الدخول إلى لوحة التحكم. أول مرة اضغطي Initialize competition ثم Open voting.
- `?view=vote` : الجمهور يمسح QR ويختار المراكز الأربعة دون تكرار.
- `?view=stage` : افتحيه على جهاز العرض واضغطي Full screen. يظهر QR وقت التصويت.
- بعد انتهاء التصويت اضغطي Close voting ثم Reveal results من لوحة التحكم. شاشة العرض تبدأ العد تلقائيًا من مجموعات متتابعة من الأصوات الفعلية بترتيب تسجيلها، حتى تثبت المراكز. لا يلزم تحديث الشاشة.
- Replay results يعيد العرض لجميع الشاشات. Replay locally يعيده على شاشة العرض الحالية فقط.
- Export ballots CSV يحفظ الأصوات للجولة الحالية بعد إغلاقها. احفظيه قبل بدء جولة جديدة. New voting round ينشئ جولة جديدة ويترك القديمة محفوظة في Firestore.

## 4. قواعد الاحتساب

4 نقاط للأول، 3 للثاني، 2 للثالث، 1 للرابع. عند التعادل يحصل المتسابقون على المركز نفسه. لا يتم إعلان فائز منفرد إذا تعادل المركز الأول؛ يتطلب ذلك قرار لجنة المسابقة. جميع الأسماء من قائمة المشاركين الأصلية.

## 5. اختبار قبل المؤتمر

- استخدمي عدة هواتف/متصفحات مستقلة للتصويت. اختبري QR والإنترنت وشاشة العرض.
- تحققي من منع اختيار الاسم نفسه مرتين، ومن منع إعادة التصويت من الحساب المجهول نفسه، ومن عدم قبول التصويت بعد الإغلاق.
- تحققي من عدم إمكانية الوصول للوحة التحكم بحساب غير مصرح له، وعدم قراءة الأصوات الخام من الجمهور.
- نفذي جولة اختبار حقيقية بأصوات فريق التنظيم ثم Export إذا رغبتِ، وبعدها New voting round قبل الجمهور.
- اختبري عددًا مناسبًا من المشاركين المتوقعين، وراجعي حدود Firebase Auth (خصوصًا تسجيل الحسابات المجهولة من شبكة واحدة) وFirestore والحصة اليومية. QR يعتمد على مكتبة CDN، مع رابط بديل عند عدم تحميلها.

## حدود مهمة

الموقع يمنع تكرار التصويت لكل Firebase UID في الجولة نفسها، وليس لكل إنسان؛ مسح بيانات المتصفح، التصفح الخاص أو جهاز آخر يمكن أن ينشئ UID آخر. إذا كانت المسابقة تتطلب صوتًا واحدًا لكل شخص بشكل صارم، أضيفي رموز دخول فريدة أو تسجيلًا موثقًا مع قائمة حضور. النتائج يحسبها حساب المنظم المخول ثم ينشر الإطارات التراكمية؛ الجمهور لا يملك صلاحية كتابة النتائج. لا توجد Cloud Functions، ولا تحقق مستقل من نتيجة المنظم على الخادم. لم يتم اختبار المشروع مع قاعدة بياناتك لأن بياناتها لم تقدم بعد. يلزم اختبار ميداني قبل اعتماد الموقع.

المراجع الرسمية: https://firebase.google.com/docs/auth/web/anonymous-auth ، https://firebase.google.com/docs/firestore/security/get-started ، https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
