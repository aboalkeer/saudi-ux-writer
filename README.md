# saudi-ux-writer

مهارة لـ Claude تكتب نصوص الواجهات العربية وتدقّقها بالفصحى واللهجة السعودية، وتنظّفها من «العرنجية»: التراكيب الإنجليزية المكتوبة بألفاظ عربية.

## What is this?

**saudi-ux-writer** is a Claude skill for writing and reviewing Arabic UI copy (buttons, error messages, notifications, empty states, headlines) in Modern Standard Arabic and the Saudi dialect.

Most Arabic interfaces are translated from English, so they end up with Arabic words arranged in English sentence patterns. This is known as *Arangiya* (عرنجية, "Arabic on the surface, English underneath"). The skill detects these patterns and rewrites the copy the way a native Saudi UX writer would: short, clear, and written for the moment the user is in.

**What it does:**
- **Audits** existing copy in a before/after table, with the type of each issue and the reason for the fix.
- **Rewrites** text into natural Arabic and fixes common grammar mistakes.
- **Writes new copy** in a warm, local Saudi voice, or in formal Arabic for legal text and fees.
- **Offers 2–3 options** when there is more than one good wording, explains each one, and recommends one.
- **Never invents** features, numbers, or claims. When a fact is missing, it leaves a placeholder such as `[duration]`.

## ماذا تفعل؟

- **تدقّق** نصوص الواجهة (أزرار، رسائل خطأ، إشعارات، شاشات فارغة) في جدول يبيّن النص قبل التصحيح وبعده، ونوع الملاحظة، وسببها.
- **تعيد الصياغة** بعربية سليمة الروح، وتصحّح أخطاء النحو والصرف الشائعة.
- **تكتب من الصفر**: عناوين وأزرار ورسائل بنبرة سعودية دافئة تناسب لحظة المستخدم.
- **تعرض خيارين أو ثلاثة** حين تحتمل الكتابة أكثر من رأي، مع سبب كل خيار وتوصية واحدة.
- **لا تخترع** ميزات أو أرقامًا لم تذكرها، وتضع مكانها علامة مثل [المدة].

## قبل وبعد

### إشعار يُقرأ في ثانية
![إشعار: قبل وبعد](images/01-notification.png)

### زر يقول ماذا سيحدث
![زر الدفع: قبل وبعد](images/02-button.png)

### تأكيد يذكر العاقبة
![رسالة تأكيد: قبل وبعد](images/03-dialog.png)

## محتوى المهارة

- **النواة:** أولويات القرار، ومتى لا تعدّل، وأنماط العمل، وطريقة اختيار الصياغة بحسب الموضع.
- **الملحق أ:** قواعد النحو والصرف والبلاغة ضد العرنجية.
- **الملحق ب:** كتابة الواجهات: أزرار الدعوة إلى الفعل، ورسائل الخطأ، ومصفوفة النبرة، وسهولة الوصول.
- **الملحق ج:** اللهجة السعودية في الواجهات: المعجم والأنماط والأمثلة.
- **الملحق د:** قالب نبرة العلامة تعبّئه لمنتجك.
- **الملحق هـ:** مجموعة اختبار من 22 حالة لقياس جودة المهارة بعد أي تعديل.
- **الملحق و:** الإبداع والتعاطف: لحظة المستخدم، ومكتبة الزوايا، والقيم السعودية، ومعجم اللحظات.

## التثبيت

**في Claude (الويب وسطح المكتب):** حمّل المجلد `saudi-ux-writer` ملف ZIP، ثم ارفعه من صفحة Plugins عبر «Add» ثم «Upload plugin».

**في Claude Code:**
```bash
git clone https://github.com/aboalkeer/saudi-ux-writer.git
cp -r saudi-ux-writer/saudi-ux-writer ~/.claude/skills/
```

## الاستعمال

اكتب طلبك عاديًا، وتشتغل المهارة تلقائيًا. مثل:
- «دقّق نصوص هذه الشاشة»
- «اكتب عنوان هيرو لتطبيق توصيل بالسعودي»
- «صغ رسالة خطأ لفشل الدفع»

## المساهمة

وجدت عرنجية لم تعالجها المهارة، أو نصًا كتبته بشكل أفضل؟ افتح Issue أو Pull Request، وأضف المثال صفًّا في الجدول المناسب بصيغة: القاعدة | قبل | بعد.

## المراجع

- أحمد الغامدي، «العرنجية»، مركز تكوين، ط1 2021، ط2 2022.
- Torrey Podmajersky، «Strategic Writing for UX».
- Kate Kiefer Lee و Nicole Fenton، «Nicely Said».
- موقع «الرصائف» للمقابلات العربية.
