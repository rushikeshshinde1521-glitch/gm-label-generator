GM LABEL GENERATOR v2.0 — IT handover notes
============================================

WHAT IT IS
  A small offline web app with two modes:
    - GM LABEL: builds a GM shipping label (Data Matrix symbol +
      human-readable text) from a scanned/pasted label string, or
      from FA + SA data typed in manually.
    - DOT PIN: builds an SA dot-peen code (round-dot Data Matrix)
      from typed VPPS, part, DUNS and trace.
  No server, no build step, no internet connection, no data leaves
  the machine.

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
                                      the engine that draws the symbol's
                                      module grid.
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

HOW TO USE — GM LABEL MODE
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
  4. Or ENTER FA + SA MANUALLY: type the Final Assembly and
     Sub-Assembly VPPS, part number, DUNS and trace in the manual
     panel. The label is generated once the FA fields are complete;
     an SA joins the label once all four of its fields are filled (a
     half-filled SA is named in the status line and left out, never
     half-encoded). "Add SA" adds more sub-assembly sections (up to
     8); each SA section has a "Remove SA" button. Scanning or
     pasting fills these same fields, and editing them rebuilds the
     label — the displayed code always matches the displayed data.
     Length checks under each field warn when a field does not match
     its GMW 15862 length, but nothing is blocked: what you type is
     what gets encoded.
  5. Pasting just a trace code updates the finish-good trace and keeps
     everything else.
  6. "Reset" clears everything — the pasted/scanned string, the manual
     fields, and the label — back to the empty state (FA blank, SA 1
     holding the SA example), ready for the next part.
  7. "Share / save label as JPEG" opens the phone share sheet (text,
     email, WhatsApp…) or downloads gm-label.jpg on a PC.
  8. "Print label" prints the label at ~3.4 x 1.5 in.

HOW TO USE — DOT PIN MODE
  1. Tap the "Dot Pin" tab. Type the SA VPPS, part number, DUNS and
     trace (the data identifiers Y, P, 12V, T are added for you).
     The dot pin code rebuilds itself as you type. The tool opens
     with the SA example Y9310100000000JP1281705712V606038362T
     A126318000000067.
  2. STYLE: "Dots" (dark dots on light — screen/print), "Metal look"
     (light dots on dark — like a real peened mark), or "Square".
  3. "Trace +1" advances the trace's trailing number by one, for
     generating the next part's code. "Load SA from label" pulls the
     SA assembly out of the current GM label. "Reset to example"
     returns to the opening SA values.
  4. LOAD FROM AN EXISTING CODE: scan with the camera, upload a
     photo (read on the phone itself), or paste a scan string. A
     full GM label string loads its SA assembly; pasting just a
     trace code updates only the trace; real dot-peen scans with
     stray characters between fields are also understood.
  5. "Share / save PNG" shares the full card (symbol + printed text
     + payload) or downloads it; "Download code only" saves the
     symbol alone; "Copy payload" copies the encoded string;
     "Print code" prints the symbol and text. (PNG, not JPEG: JPEG
     smears dot edges.)
  6. SCANNING THE RESULT WITH GM SCAN PRO: a dot pin is one SA
     assembly — set FA = 0, SA = 1 in GM Scan Pro (Scan tab or Dot
     Pin tab) and scan. The code validates as the SA (Converter)
     assembly.

STANDARDS
  Label payload: ISO/IEC 15434 envelope — starts with "[)><RS>06",
    ends with "<RS><EOT>".
  Dot pin payload: one continuous string "Y…P…12V…T…" (53
    characters at standard lengths) — no envelope, no separators.
  GMW 15862 field order per assembly: VPPS, Part, DUNS, Trace.
  Data identifiers: VPPS="Y", Part="P", DUNS="12V", Trace="T".
  Field lengths: VPPS 14 (13 digits + 1 letter), Part 8 digits,
    DUNS 9 digits, Trace 16 characters.
  Label separators: <RS> (0x1E) between assemblies, <GS> (0x1D)
    between fields, <EOT> (0x04) at the end.
  Only the first (finish-good) assembly is printed as text on a
    label; all assemblies are encoded in the Data Matrix.
  Dot pin symbol: Data Matrix ECC200. Dots are drawn at 1.08x module
    pitch so neighbouring dots overlap slightly and the finder edges
    stay connected; ratios under 1.0 were verified to fail ordinary
    scanner decode (2026-12-03 round-trip tests).

WHERE TO CHANGE THINGS (inside GM_Label_Generator.html, 2nd script block)
  New scanner spelling of control chars .... normalizeControlCharacters
  New field / different field order ......... CONFIG.fieldsInOrder
  Different printed text block .............. CONFIG.printedLines
  Field lengths / manual-entry checks ....... CONFIG.fieldRules
  Max SA sections in manual entry ........... CONFIG.maxSaSections
  Dot size, quiet zone, style colours ....... CONFIG.dotpin
  Label / JPEG / PNG sizes .................. CONFIG.jpeg, CONFIG.dotpin.png
  Field lengths for separator-less recovery . CONFIG.strippedFieldLengths
  Shorter separator-less variant ............ parseAssembliesByShortShape
    (P+6 digits, bare "V" normalised to "12V", fields cut at the next
    field identifier instead of by fixed length)
  Code layout: 1) INPUT PARSING  2) LABEL MODEL  3) MANUAL ENTRY
               4) RENDERING      5) EXPORT       6) DOT PIN
               7) SCANNING       8) PHOTO UPLOAD, then UI WIRING.
  Each layer is commented; a change in one should not need the others.

SUPPORT
  Contact the Manufacturing / Product Quality Engineering team.
