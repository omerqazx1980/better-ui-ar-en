> **نسبة العمل:** هذه ترجمة مجتمعية غير رسمية لملف من تأليف **Jakub Krehel**، من المستودع الأصلي <https://github.com/jakubkrehel/skills>، برخصة MIT. هذه الترجمة غير تابعة للمؤلف ولا معتمدة منه، وقد تُرجمت من الملف الأصلي `surfaces.md` مع الحفاظ على كل القيم والرموز الدقيقة كما هي.

# الأسطح

وصفات لنصف القطر المتمركز والمحاذاة البصرية وحلقات الظل وحدود الصور.

## نصف قطر الحدود المتمركز

```
outerRadius = innerRadius + padding + borderWidth
```

```css
/* جيد: أنصاف أقطار متمركزة */
.card {
  border-radius: 20px; /* 12 + 8 */
  padding: 8px;
}
.card-inner {
  border-radius: 12px;
}

/* سيئ: نفس نصف القطر في كليهما */
.card {
  border-radius: 12px;
  padding: 8px;
}
.card-inner {
  border-radius: 12px;
}
```

```tsx
// جيد: نصف القطر الخارجي يحسب الحشو
<div className="rounded-2xl p-2">       {/* 16px نصف قطر، 8px حشو */}
  <div className="rounded-lg">          {/* 8px نصف قطر = 16 - 8 */}
    ...
  </div>
</div>

// سيئ: نفس نصف القطر في كليهما
<div className="rounded-xl p-2">
  <div className="rounded-xl">
    ...
  </div>
</div>
```

## المحاذاة البصرية

### الأزرار التي فيها نص وأيقونة

ابدأ جهة الأيقونة بحشو أقل بمقدار `2px` من جهة النص، ثم احكم بالعين.

```css
/* جيد: حشو أقل في جهة الأيقونة الخلفية */
.button-with-icon {
  padding-inline-start: 16px;
  padding-inline-end: 14px;
}

/* سيئ: الحشو المتساوي يدفع الأيقونة ظاهرياً إلى الخارج */
.button-with-icon {
  padding-inline: 16px;
}
```

```tsx
// Tailwind
<button className="ps-4 pe-3.5 flex items-center gap-2">
  <span>Continue</span>
  <ArrowRightIcon />
</button>
```

### مثلثات زر التشغيل

المثلث الممركز حسب صندوقه المحيط يبدو مدفوعاً نحو جهته المسطحة، فأزِحه نحو رأسه:

```css
.play-button svg {
  transform: translateX(2px); /* فيزيائي عن قصد: أيقونات التشغيل لا تُعكَس أبداً */
}
```

### الأيقونات غير المتماثلة

النجوم والأسهم وعلامات الإقحام تحمل وزناً بصرياً غير متساوٍ. أصلح `viewBox` أو المسار في ملف SVG، حتى لا يحتاج المكون إلى إزاحة إضافية. وحيث لا يمكن تغيير الأصل، أزِح غلافه:

```tsx
<span className="translate-x-px">
  <StarIcon />
</span>
```

## وصفات الظل

### الوضع الفاتح

ثلاث طبقات. الأولى تعمل كحلقة بمقدار 1px، والثانية تضيف ارتفاعاً، والثالثة عمقاً محيطياً:

```css
:root {
  --shadow-border:
    0px 0px 0px 1px oklch(0 0 0 / 0.06),
    0px 1px 2px -1px oklch(0 0 0 / 0.06),
    0px 2px 4px 0px oklch(0 0 0 / 0.04);
  --shadow-border-hover:
    0px 0px 0px 1px oklch(0 0 0 / 0.08),
    0px 1px 2px -1px oklch(0 0 0 / 0.08),
    0px 2px 4px 0px oklch(0 0 0 / 0.06);
}
```

### الوضع الداكن

ظلال العمق تختفي على الخلفيات الداكنة، لذا يبقي الوضع الداكن حلقة بيضاء واحدة:

```css
/* أعد التعريف تحت محدد الوضع الداكن في المشروع */
--shadow-border: 0 0 0 1px oklch(1 0 0 / 0.08);
--shadow-border-hover: 0 0 0 1px oklch(1 0 0 / 0.13);
```

### الاستخدام

```css
.card {
  border: 1px solid transparent; /* وضع الألوان المفروضة يسقط box-shadow ويرسم هذا الحد */
  box-shadow: var(--shadow-border);
  transition-property: box-shadow;
  transition-duration: 150ms;
  transition-timing-function: ease-out;
}

.card:hover {
  box-shadow: var(--shadow-border-hover);
}
```

الحد الشفاف يبقي حجم الصندوق كما هو مع الحد الذي يحل محله.

## حدود الصور

```css
:root {
  --image-outline: oklch(0 0 0 / 0.1);
}
/* أعد التعريف تحت محدد الوضع الداكن في المشروع */
--image-outline: oklch(1 0 0 / 0.1);

.content-image {
  outline: 1px solid var(--image-outline);
  outline-offset: -1px;
}
```

```tsx
<img
  className="outline outline-1 -outline-offset-1 outline-black/10 dark:outline-white/10"
  src={src}
  alt={alt}
/>
```

لا تستخدم أبداً `outline-slate-*` أو `outline-zinc-*` أو `outline-neutral-*` أو أسود قريباً من لوحة الألوان مثل `#111827`.

استخدم `outline` بدلاً من `border` لأنه لا يغيّر حجم الصورة أبداً. وعند `outline-offset: -1px` يجلس داخل الحافة مباشرة ويتبع نصف قطر الزاوية.
