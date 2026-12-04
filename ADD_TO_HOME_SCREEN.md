# Add GM Label Generator to your Home Screen

Open this link first, on the phone you will use at the customer site:

**https://rushikeshshinde1521-glitch.github.io/gm-label-generator/GM_Label_Generator.html**

You need internet the first time the page opens. After that it opens like
an app from your home screen, with its own icon (a white Data Matrix code
on dark blue).

---

## Android (Chrome)

1. Open the link above in **Chrome**.
2. Tap the **three dots (⋮)** at the top right.
3. Tap **Add to Home screen**.
   - On some phones it says **Install app** instead — tap that, it is the
     same thing.
4. If it asks for a name, leave it as **GM Label** and tap **Add** (or
   **Install**).
5. The **GM Label** icon appears on your home screen. Tap it to open the
   tool.

## iPhone (Safari)

1. Open the link above in **Safari**. (It must be Safari — the option does
   not appear in Chrome on iPhone.)
2. Tap the **Share** button (the square with an arrow pointing up) at the
   bottom of the screen.
3. Scroll down the share sheet and tap **Add to Home Screen**.
4. If it asks for a name, leave it as **GM Label** and tap **Add** at the
   top right.
5. The **GM Label** icon appears on your home screen. Tap it to open the
   tool full-screen, without the Safari address bar.

## What it does

The tool has two modes at the top: **GM Label** and **Dot Pin**.

GM Label mode:

- **Scan label** — point the camera at the Data Matrix on the part's
  label. The data loads in with no checks. **Upload photo** and pasting
  a scan string work the same way.
- **Enter FA + SA manually** — type the Final Assembly and Sub-Assembly
  VPPS, part number, DUNS and trace to generate a label without
  scanning. The label appears once the FA fields are complete; an SA
  joins once all four of its fields are filled. **Add SA** adds more
  sub-assemblies.
- **Reset** — clears everything back to empty, ready for the next part.
- **Share / save label as JPEG** or **Print label**.

Dot Pin mode (SA dot-peen code):

- **Type** VPPS, part number, DUNS and trace — the dot pin code
  rebuilds itself as you type.
- **Dots / Metal look / Square** — three ways to draw the code.
- **Trace +1** — next part's trace in one tap. **Load SA from label**
  pulls the SA out of the current GM label.
- **Share / save PNG**, **Download code only**, **Copy payload**, or
  **Print code**. Scan it in GM Scan Pro with FA = 0, SA = 1.

## If something goes wrong

- **No "Add to Home screen" on Android:** make sure you opened the link
  in Chrome, not in another app's built-in browser (for example from
  inside WhatsApp or Gmail — tap the three dots there and choose
  "Open in Chrome").
- **No "Add to Home Screen" on iPhone:** make sure you opened the link
  in Safari. If you opened it from a message or email, tap the Share
  button and choose "Open in Safari" first.
- **Camera won't start:** the browser needs camera permission. Allow it
  when asked. If you tapped "Block" by mistake, open the phone's
  Settings, find Chrome (Android) or Safari (iPhone), and turn the
  camera permission back on. Pasting the scan string still works
  without the camera.
- **Page won't open:** check you have internet. The tool needs a
  connection to load.
