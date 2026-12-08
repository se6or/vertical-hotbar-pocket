<div dir="rtl">

# Vertical Hotbar Pocket

حزمة موارد (Resource Pack) لماينكرافت Bedrock على واجهة Pocket UI بالآيباد. الإصدار **0.1.20**.

الشريط السريع (Hotbar) يننقل لأسفل يمين الشاشة بشكل شبكة 3×3، وزر النقاط الثلاث (⋯) يكون بآخر خلية من الصف. اللمسة بإصبع واحد تشتغل بدون ما تحتاج إصبع ثاني للكاميرا.

![معاينة](pack_icon.png)

## التحميل

من صفحة [Releases](../../releases) نزل ملف `Vertical-Hotbar-Pocket-0_1_20.mcpack`.

## التثبيت

1. افتح ملف `.mcpack` بماينكرافت، راح تشوف رسالة "Import Started".
2. من القائمة الرئيسية روح إلى **Settings → Global Resources** وفعّل الحزمة **قبل** ما تضيفها لأي عالم.
3. ادخل العالم وتأكد إن الحزمة مفعّلة من **Resource Packs**.
4. إذا عندك نسخة قديمة من هالحزمة، عطّلها. لازم يكون مفعّل نسخة وحدة بس.
5. اطلع من العالم وارجع ادخله بعد ما تغيّر الحزم.

## الملفات

- `Vertical-Hotbar-Pocket-0_1_20.mcpack`: ملف الحزمة الجاهز للتثبيت.
- `manifest.json` و `pack_icon.png` و `ui/hud_screen.json`: مصدر الحزمة للتعديل.

## تعديل الموقع والحجم

عدّل ملف `ui/hud_screen.json` وبعدها ابنِ الحزمة من جديد:

- الموقع: `hotbar_panel_pocket_5x2` (خاصية `offset`).
- حجم الخلية: `gui_hotbar_grid_item_4x3` و `hotbar_ellipsis_cell`.

أمر البناء:

```bash
zip -r Vertical-Hotbar-Pocket.mcpack manifest.json pack_icon.png ui
```

</div>
