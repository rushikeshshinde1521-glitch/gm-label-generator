GM LABEL GENERATOR — IT handover notes
========================================

WHAT IT IS
  A small offline web app that builds a GM shipping label (Data Matrix
  symbol + human-readable text) from a pasted scan string. No server,
  no build step, no internet connection, no data leaves the machine.

FILES
  GM_Label_Generator.html        The whole app in ONE self-contained file.
                                 Share this file alone (e.g. to the
                                 shopfloor) — double-click it and it runs,
                                 from a shared drive or intranet folder.
                                 (Camera scanning from the file alone works
                                 only where the browser has a built-in
                                 barcode detector — Android Chrome/Edge.
                                 For iPhones, serve the whole folder below,
                                 or use the GitHub Pages link.)
                                 
                                 Inside the file are two <script> blocks:
                                   1. The FIRST block is the third-party
                                      barcode library (bwip-js v4.3.0,
                                      open-source Data Matrix ECC200
                                      encoder). Minified, do-not-touch —
                                      but it must stay in the file, it is
                                      the engine that draws the symbol.
                                   2. The SECOND block is the app's own
                                      code: plain hand-written
                                      HTML/CSS/JavaScript, commented for
                                      handover. That is the part to read
                                      and modify.
  vendor/zxing_reader.js
  vendor/zxing_reader.wasm       The camera scanner's decode engine
                                 (ZXing-C++, open source, vendored — the
                                 same files GM Scan Pro uses). Needed only
                                 for scanning on browsers without a
                                 built-in detector (iPhones). Keep them in
                                 a "vendor" folder next to the HTML file.
  README_GM_Label_Generator.txt  This file.

HOW TO USE
  1. SCAN the label: tap "Scan label", point the back camera at the
     Data Matrix. The decoded string loads exactly as if pasted —
     nothing is checked or validated at this step.
  2. Or UPLOAD A PHOTO of the label: tap "Upload photo" and pick a
     picture (or take one). The code is read from the photo on the
     phone itself — the photo never leaves the device. If the photo
     can't be read, try a closer, well-lit, straight-on shot, or
     paste the string instead.
  3. Or PASTE a scan string from Scandit, Keyence, or a barcode data
     generator into the text box. The label rebuilds automatically.
     (The box also accepts raw scanner output with real control
     characters, <RS>/<GS>/<EOT> and <0x1E>/<0x1D>/<0x04> spellings,
     and even separator-less Scandit copies, which are recovered by
     fixed field lengths.)
  4. EDIT any field (Part, VPPS, DUNS, Trace) in the panel under the
     label. The Data Matrix rebuilds itself as you type. No checks
     are run on what you type — what you enter is what gets encoded.
     Edits apply to the finish-good assembly (the printed one);
     component assemblies stay as scanned.
  5. Pasting just a trace code updates the finish-good trace and keeps
     everything else.
  6. "Reset" clears everything — the pasted/scanned string, the edited
     fields, and the label — back to the empty state, ready for the
     next part.
  7. "Share / save label as JPEG" opens the phone share sheet (text,
     email, WhatsApp…) or downloads gm-label.jpg on a PC.
  8. "Print label" prints the label at ~3.4 x 1.5 in.

STANDARDS
  ISO/IEC 15434 envelope: payload starts with "[)><RS>06", ends
    with "<RS><EOT>".
  GMW 15862 field order per assembly: VPPS, Part, DUNS, Trace.
  Data identifiers: VPPS="Y", Part="P", DUNS="12V", Trace="T".
  Separators: <RS> (0x1E) between assemblies, <GS> (0x1D) between
    fields, <EOT> (0x04) at the end.
  Only the first (finish-good) assembly is printed as text; all
  assemblies are encoded in the Data Matrix.

WHERE TO CHANGE THINGS (inside GM_Label_Generator.html, 2nd script block)
  New scanner spelling of control chars .... normalizeControlCharacters
  New field / different field order ......... CONFIG.fieldsInOrder
  Different printed text block .............. CONFIG.printedLines
  Label / JPEG sizes ........................ CONFIG.jpeg
  Field lengths for separator-less recovery . CONFIG.strippedFieldLengths
  Shorter separator-less variant ............ parseAssembliesByShortShape
    (P+6 digits, bare "V" normalised to "12V", fields cut at the next
    field identifier instead of by fixed length)
  Code layout: 1) INPUT PARSING  2) LABEL MODEL
               3) RENDERING      4) EXPORT, then UI WIRING.
  Each layer is commented; a change in one should not need the others.

SUPPORT
  Contact the Manufacturing / Product Quality Engineering team.
