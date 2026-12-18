النسخة النهائية — منصة مستر مصطفى يوسف للفيزياء

سبب مشكلة النسخة السابقة:
- كانت تستخدم Cloud Firestore.
- مشروع Firebase الحالي في اللقطات يعرض أن Database (default) في Firestore غير موجود، لذلك ظهرت رسالة Firestore Database not found وتوقفت الصفحة.

ما تم تغييره:
1) تم نقل تخزين بيانات الطلاب بالكامل إلى Firebase Realtime Database باستخدام databaseURL الموجودة في إعداد المشروع.
2) لم يعد index.html أو admin.html يستدعي Firestore، وبالتالي لا يظهر خطأ Database (default) not found.
3) تم الحفاظ على تسجيل الإدارة بكلمة السر فقط.
4) إضافة/تحديث الطالب لا تنشئ حساب Firebase مكرراً إذا كان سجل الطالب موجوداً.
5) عند إنشاء طالب جديد يتم إنشاء حساب Authentication وكلمة سر عشوائية وتظهر للمدير مرة واحدة فقط.
6) بيانات كلمة السر لا يتم تخزينها داخل Realtime Database.
7) تم إضافة لوحة إدارة احترافية: إضافة، تحديث، حذف، بحث، مصروفات، حضور، مستوى، ملاحظات.
8) صفحة الطالب أصبحت متجاوبة ومصممة بشكل احترافي، وتشمل الملف الشخصي والمصروفات والاختبارات والحضور والتحليل والتقرير اليومي.

بيانات Firebase المستخدمة هي بيانات Web App الموجودة في الملفات الحالية، مع Realtime Database:
https://mr-elking-default-rtdb.europe-west1.firebasedatabase.app

مهم جداً قبل الرفع:
- في Firebase Console افتح Realtime Database > Rules.
- انسخ محتوى database.rules.json والصقه ثم اضغط Publish.
- يجب أن يكون حساب الإدارة admin@mostafa-yousef.com موجوداً في Authentication، وكلمة السر التي تدخلها في لوحة الإدارة هي كلمة سر حساب Firebase نفسه. لا يتم وضع كلمة السر داخل الكود.
- لا تضع أي Service Account JSON أو private key داخل ملفات الموقع.

الرفع:
- ارفع index.html وadmin.html فقط إذا كان الموقع يحتاج صفحتي الموقع.
- احتفظ database.rules.json لاستخدامه داخل Firebase Console.


تحديث الحضور بالباركود:
- صفحة الطالب تعرض باركود Code 128 للكود الخاص به داخل الملف الشخصي.
- لوحة الإدارة تحتوي على ماسح كاميرا: افتح الكاميرا ثم وجّهها للباركود، وسيتم تسجيل الحضور مباشرة في Realtime Database تحت attendance/YYYY-MM-DD.
- يوجد إدخال يدوي للكود كبديل إذا لم تسمح المتصفّح بالكاميرا.
- تم إضافة قواعد Firebase لمسارات attendance وattendanceSessions.
- لا تغيّر التصميم الأساسي؛ تمت إضافة وظيفة الحضور داخل نفس الهوية البصرية.

مهم: بعد تحديث database.rules.json اضغط Publish في Realtime Database > Rules.
