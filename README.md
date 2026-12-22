<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# جسون

**تحليل JSON وقراءتها وكتابتها**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

**العربية** · [English](docs/en/README.md)

</div>

<div dir="rtl">

تقرأ الحزمة نص JSON في وثيقة تفحص قيمها واحدة بعد أخرى، وتكتب الوثائق نصا. وتقول الأخطاء ما الخلل وأين، بالعربية أو الإنجليزية.

## الميزات

- تحليل صارم، بنوع كل خطأ وموضعه
- تحتفظ الأعداد بنصها الأصلي، فلا يضيع منها رقم
- التعشيش محدود بـ 512 مستوى، فلا يستنفد المدخل العدائي المكدس
- هروب نصوص يمكن استعماله وحده
- دعم ترميز JSON الذي يشتقه المترجم للسجلات والتعدادات

## التثبيت

باستعمال [سوباكس](https://github.com/sultan-language/supax)، من دليل المشروع:

<div dir="ltr">

```sh
supax add json
```

</div>

## الوحدات

| الوحدة | الاسم الإنجليزي | المحتوى |
|---|---|---|
| `جسون.تحليل` | `json.parse` | التحليل |
| `جسون.قيمة` | `json.value` | الوثائق والقيم |
| `جسون.إلى_نص` | `json.stringify` | الكتابة |
| `جسون.هروب` | `json.escape` | هروب النصوص |
| `جسون.اشتقاق` | `json.derive` | دعم الترميز والفك المشتقين |
| `جسون.فشل` | `json.failure` | التحويل إلى نوع الخطأ القياسي |

## ملاحظات

- إذا تكرر مفتاح في كائن بقيت القيمة الأخيرة.

## الاعتماديات

تثبت تلقائيا: [fnv](https://github.com/supax0/fnv)

## الترخيص

[MIT](LICENSE)

</div>
