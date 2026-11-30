# GM Label Generator

Builds a GMW 15862 shipping label (Data Matrix symbol + human-readable text) from a scanned or pasted GM label string.

**Use it here:** https://rushikeshshinde1521-glitch.github.io/gm-label-generator/GM_Label_Generator.html

**Put it on your phone's home screen:** see [ADD_TO_HOME_SCREEN.md](ADD_TO_HOME_SCREEN.md) (Android + iPhone steps).

## How it works

1. **Scan the label** with the camera, or **upload a photo** of it (decoded on the phone — the photo never leaves the device), or **paste** a scan string (Scandit, Keyence, or barcode-generator output).
2. **Edit any field** — Part, VPPS, DUNS, Trace — and the Data Matrix rebuilds itself. Nothing is validated; what you type is what gets encoded.
3. **Share / save as JPEG** or **print** the label.

## Files

- `GM_Label_Generator.html` — the whole app. The barcode engine (bwip-js, Data Matrix ECC200) is fenced in the first `<script>` block; the hand-written app code is in the second, commented for handover.
- `vendor/` — the ZXing-C++ decode engine used for camera scanning on browsers without a built-in barcode detector (iPhones). Same files as GM Scan Pro.
- `README_GM_Label_Generator.txt` — IT handover notes.

No server, no build step, no internet needed after the page loads, no data leaves the device.
