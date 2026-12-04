# GM Label Generator

Builds GMW 15862 Data Matrix codes in two modes: a **GM shipping label** (symbol + human-readable text, ISO 15434 envelope) and an **SA dot pin** (dot-peen code for sub-assemblies).

**Use it here:** https://rushikeshshinde1521-glitch.github.io/gm-label-generator/GM_Label_Generator.html

**Put it on your phone's home screen:** see [ADD_TO_HOME_SCREEN.md](ADD_TO_HOME_SCREEN.md) (Android + iPhone steps).

## GM Label mode

1. **Scan the label** with the camera, **upload a photo** of it (decoded on the phone — the photo never leaves the device), or **paste** a scan string (Scandit, Keyence, or barcode-generator output). Or skip scanning entirely:
2. **Enter FA + SA manually** — type the Final Assembly and Sub-Assembly VPPS, part number, DUNS and trace. The label generates as soon as the FA fields are complete; an SA joins once all four of its fields are filled. **Add SA** adds more sub-assemblies. Scanning/pasting fills these same fields, and editing them rebuilds the label.
3. **Share / save as JPEG** or **print** the label.

Length checks warn but never block: what you type is what gets encoded.

## Dot Pin mode

1. **Type the SA data** — VPPS, part number, DUNS, trace. The dot pin code rebuilds itself as you type. A dot pin carries one SA assembly as a continuous `Y…P…12V…T…` string (no label envelope), drawn as round dots.
2. **Pick a style** — Dots, Metal look (light dots on dark), or Square. **Trace +1** advances the trace; **Load SA from label** pulls the SA out of the current GM label.
3. **Share / save PNG**, **Download code only**, **Copy payload**, or **Print code**. Scan it in GM Scan Pro with **FA = 0, SA = 1**.

## Files

- `GM_Label_Generator.html` — the whole app. The barcode engine (bwip-js, Data Matrix ECC200) is fenced in the first `<script>` block; the hand-written app code is in the second, commented for handover.
- `vendor/` — the ZXing-C++ decode engine used for camera scanning on browsers without a built-in barcode detector (iPhones). Same files as GM Scan Pro.
- `README_GM_Label_Generator.txt` — IT handover notes.

No server, no build step, no internet needed after the page loads, no data leaves the device.
