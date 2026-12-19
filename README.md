# Chatty

مشروع تطبيق مراسلة مبني باستخدام Flutter، بواجهة عربية/إنجليزية ودعم RTL/LTR.

## بناء APK

ملف المصدر الكامل موجود في `Chatty_Project.tar.xz`. عند رفعه إلى الفرع `main` يبدأ GitHub Actions تلقائيًا في بناء نسخة Android Debug APK.

تابع البناء من:
https://github.com/sasa-antilaqatuk/Chatty/actions

عند نجاح البناء:
1. افتح آخر تشغيل ناجح في Actions.
2. من قسم Artifacts نزّل `chatty-android-debug-apk`.
3. فك الضغط لتحصل على `app-debug.apk` وملف `SHA256SUMS.txt`.

## حالة الإصدار

- الـ APK الناتج نسخة Debug للاختبار، وليس إصدارًا موقّعًا للنشر على Google Play.
- GitHub Actions يبني التطبيق فقط؛ لا يشغّل خادم المحادثات.
- التطبيق يعتمد على Firebase. يلزم إعداد Firebase الخاص بالمشروع وتوليد `firebase_options.dart` وربط خدماته قبل اختبار تسجيل الدخول والمحادثات الحقيقية.
- لا تعتبر OTP أو الإشعارات أو المكالمات مختبرة على أجهزة حقيقية قبل إكمال إعداد خدماتها وتجربتها.
