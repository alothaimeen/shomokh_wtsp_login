# مزامنة تطوير الإضافة بين المستودعين

تعتمد هذه النسخة مستودعين:

- `origin`: https://github.com/alothaimeen/shomokh_wtsp_login
- `upstream`: https://github.com/Smartlearn-edu/moodle-qlogin_shomokh

يضع المطور الآخر تحديثاته في `upstream`، وتوضع تحديثات حساب `alothaimeen` في
فروع وطلبات دمج داخل `origin`. بهذه الطريقة يستطيع الطرفان معرفة صاحب كل تغيير
ومراجعته دون نسخ ZIP يدويًا أو فقد تاريخ Git.

## جلب تحديثات Smartlearn

```bash
git fetch upstream
git switch main
git merge --ff-only upstream/main
git push origin main
```

إذا كان `main` الشخصي يحتوي تغييرات غير موجودة في Smartlearn، لا تستخدم
`--ff-only` ولا force-push. أنشئ فرع مزامنة وادمج التغييرات فيه، ثم افتح Pull
Request بعد حل التعارضات واختبار الإضافة.

## بدء تطوير جديد

```bash
git switch main
git pull --ff-only origin main
git switch -c fix/short-description
```

بعد التعديل والاختبار:

```bash
git add <files>
git commit -m "fix: describe the verified change"
git push -u origin fix/short-description
```

ثم افتح Pull Request إلى `origin/main`. شارك رابط الطلب مع المطور الآخر؛ سيعرض
GitHub كل الملفات والأسطر والاختبارات المتغيرة من حساب `alothaimeen`.

## قواعد مهمة

- لا تعدّل Moodle Core أو `local_qlogin` أو `local_phoneverify`.
- لا ترفع أسرار Resend أو Meta أو `config.php` أو ملفات البيئة.
- لا تدمج قبل نجاح الفحوص الآلية واختبار staging المتأثر.
- احتفظ بـ`upstream` للقراءة والمزامنة، واجعل الرفع المعتاد إلى `origin` فقط.
