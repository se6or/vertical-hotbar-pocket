# Vertical Hotbar Pocket

<p align="center">
  <img src="preview.png" alt="Preview" width="256">
</p>

<div dir="rtl">

## العربية

باك ريسورس لـ Minecraft Bedrock يغيّر الهوتبار في واجهة Pocket على الآيباد. الإصدار **0.1.27**.

- الهوتبار ينحط تحت باليمين بشكل شبكة 3×3.
- خانة اليد الثانية تظهر بالعمود الأخير، بالصف الثاني فوق زر الثلاث نقاط، وتعرض غرض اليد الثانية.
- زر الـ 3 نقاط بآخر صف، يفتح الإنفنتوري.
- الضغط على الخانات يشتغل من أول لمسة بدون ما تحتاج إصبع ثاني على الكاميرا.
- شريط الـ XP ينحط تحت بالنص ويتعبى حسب الـ XP.

### التثبيت

1. نزّل ملف `Vertical-Hotbar-Pocket-0_1_27.mcpack` وافتحه بتطبيق Minecraft، وراح تشوف رسالة "Import Started".
2. من القائمة الرئيسية، ادخل **Settings ← Global Resources** وفعّل الباك قبل ما تدخل العالم.
3. ادخل العالم وتأكد إن الباك ظاهر بقائمة Resource Packs.
4. إذا عندك نسخة قديمة من الباك، احذفها. لازم تكون نسخة وحدة بس مفعّلة.
5. إذا غيّرت الباك، اطلع من العالم وادخله مرة ثانية.

### ملاحظات

- الباك مخصص لواجهة Pocket. إذا تلعب على Classic، ما راح يبين التغيير.
- إذا تبي الباك يشتغل مع لاعبين بالسيرفر، فعّل **Shared packs** من إعدادات العالم، وإلا كل لاعب يضيفه بجهازه.
- الباك جُرّب على الآيباد، وعلى الأندرويد ممكن يختلف الشكل شوي.

### الملفات

- `Vertical-Hotbar-Pocket-0_1_27.mcpack`: الباك الجاهز للتثبيت.
- `ui/hud_screen.json`: ملف الواجهة، تعدل منه الموقع والحجم.
- `manifest.json` و`pack_icon.png`: إعدادات الباك وأيقونته.

### تعديل الموقع والحجم

الموقع يتحدد من `offset` في `hotbar_panel_pocket_5x2`، والحجم من `gui_hotbar_grid_item_4x3` و`hotbar_ellipsis_cell`. بعد التعديل، ابنِ الباك بهالأمر:

```bash
zip -r Vertical-Hotbar-Pocket.mcpack manifest.json pack_icon.png ui
```

</div>

---

## English

A Minecraft Bedrock resource pack that changes the hotbar in Pocket UI on iPad. Version **0.1.27**.

- The hotbar sits at the bottom-right as a 3×3 grid.
- The offhand slot appears in the rightmost column, in the second row above the three-dots button, and displays the offhand item.
- The three-dots button is in the last row and opens the inventory.
- Tapping a slot works on the first touch, without a second finger on the camera.
- The XP bar sits at the bottom center and fills with your XP.

### Install

1. Download `Vertical-Hotbar-Pocket-0_1_27.mcpack` and open it with Minecraft. You'll see "Import Started".
2. From the main menu, go to **Settings → Global Resources** and activate the pack before entering a world.
3. Enter the world and confirm the pack appears under Resource Packs.
4. If you have an older version, delete it. Only one version should be active.
5. After changing packs, leave the world and re-enter.

### Notes

- The pack targets Pocket UI. On Classic UI the changes won't show.
- To apply it to all players on a server, enable **Shared packs** in the world settings. Otherwise each player must add the pack on their own device.
- Tested on iPad. On Android the layout may differ slightly.

### Files

- `Vertical-Hotbar-Pocket-0_1_27.mcpack`: the installable pack.
- `ui/hud_screen.json`: the HUD file, where position and size are set.
- `manifest.json` and `pack_icon.png`: pack metadata and icon.

### Changing position and size

Position comes from `offset` in `hotbar_panel_pocket_5x2`. Size comes from `gui_hotbar_grid_item_4x3` and `hotbar_ellipsis_cell`. After editing, build the pack with:

```bash
zip -r Vertical-Hotbar-Pocket.mcpack manifest.json pack_icon.png ui
```

## License

Not specified. Ask the author before reusing or redistributing.
