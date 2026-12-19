# عهدة UUES (UUES Petty Cash) — handover for Claude Code

A live, installable web app (PWA) used by UUES staff to record petty-cash custodies by voice and export the
official **UUES EXPENSES REPORT** form (Excel / PDF). Built and maintained with Claude Code for
**Eng. Elsayed Harfoush** (UUES automation engineer). Reply to him in **Egyptian Arabic**, short, with English
terms on their own lines. He is not a CLI user: **do the work yourself** (run git / gh / tests) — never hand him
shell commands to paste.

## Two Claude accounts — keep everything synced (he switches accounts when credit runs out)
He works on this repo from two Claude Pro accounts (Gmail + Apple). The other account knows ONLY what is in
this repo, so GitHub is the single source of truth — never leave work only in the chat or a local folder.
- **Start of every session:** `git pull` on main, then `git fetch origin wip` — if a `wip` branch exists,
  unfinished work is waiting: check it out, read the «⏸️ Handoff» note below, continue from there.
- **After every finished task:** update «Status» below (one short line), commit, push to `main`, and confirm
  the push succeeded. Do this without being asked.
- **Unfinished work** (he says «سلّم» / «هبدّل» / «الرصيد بيخلص», or a session is ending mid-task): do NOT
  push half-done code to `main` — main is LIVE for all colleagues. Commit it to branch `wip`, push, and write
  a «⏸️ Handoff» line under Status: what's done, what's left, the exact next step. When that work is finished,
  merge `wip` into `main`, delete `wip`, and remove the handoff line.
- After pushing, tell him in one line that everything is uploaded.
- **Session log** (chats don't move between accounts, so this list replaces them): every session adds ONE
  line at the top of `SESSIONS.md` — `YYYY-MM-DD HH:MM · <short Arabic title of what he asked> · <what was done>
  · <open item, if any>` — and pushes it with the rest. When he asks «المحادثات» / «سجل الجلسات» / «كنا بنعمل
  إيه», show him the latest lines as a numbered list; when he picks one, continue that work.

## Status
- **v2026.12.19.3** (2026-12-19): he said the projects came in the overtime app but NOT here. The live site added them fine in an iPhone test, so most likely his app was still on the old version (resumed, update bar not tapped) or the «عهدة جديدة» chips showed only used projects. Now the chips show used + newest codes (8) + «و N مشروع كمان»; `syncProj()` also runs when the app comes back to the front.
- **v2026.12.19.2** (2026-12-19): he wants the projects to arrive WITH THE UPDATE for everyone, no pasting (he OK'd the names being on this public site). `projects.json` `{v,p:[[name,code],…]}` (from the SharePoint list) is fetched at every start (network only, SW skips it like version.json); when its `v` differs from `localStorage.uues_projv` the projects are added once (same name or same file code = skipped) + toast. To refresh the list: edit `projects.json`, bump its `v` (no app release needed). Same file in the overtime repo.
- **v2026.12.19.1** (2026-12-19): he asked for the SharePoint project names as a pick-list. The 43 folders of `Engineering/Documents/00- Active Projects/Project list 2026` + `Project List 2025` come as ONE import code `UUES1.<base64url {v:1,c:[],p:[[name,code],…]}>` (kept out of this public repo; copy in the private repo `-claude-kit/apps/uues-projects/`). `importCode` with no custodies = «هتضيف N مشروع» confirm; `mergeBackup` treats a project with the same file code as the same project (keeps his own name). `renderProjects` chips: last-used 6 only, typing filters the whole list by name or code. Same code works in his overtime app.
- **v2026.12.08.2** (2026-12-08): card wording - a generic invoice read «دي فاتورة فاتورة» / "This is a Invoice receipt" → «دي فاتورة» / "This is a receipt". Click-through on the LIVE site (test QR 115.00 + OCR 57.50 with cash 100 on it) AR + EN OK.
- **v2026.12.08.1** (2026-12-08): he said the receipt TOTAL reads wrong (urgent). `qrReceipt()` reads the ZATCA QR first (exact total / date / seller), OCR fallback = eng psm 6 + rules (riyal sign, purchase amount, fuel litres × price, counts never sure). 29 real receipts: 7 → 20 right. Bench: `E:\Work\Automation_Tools\petty_cash_app
eceipt_bench`.
- **v2026.12.05.4** (2026-12-05): he said the icon background is black in day mode + «اختار اسم» instead of «عهدة TrueLoop» →
  home-screen icons = WHITE background + the colour TrueLoop mark (from `TrueLoop_Brand\logo\png_hd\TrueLoop_mark.png`, old navy ones in
  %TEMP%\petty_old_icons_navy), icon URLs `?v=3`; app name «عهدتي» / EN «Ohdati Petty Cash» (title, manifest, apple title, splash, header,
  About, install texts, QR poster, offline page); TrueLoop stays as the logo. `uues_icon='new'` (navy icon of .2/.3) with data now counts as
  'old' → it shows «📲 انقل» too; an empty icon born now = 'w' → «📥 رجّع ملف النقل».
- **v2026.12.05.3** (2026-12-05): he said «🌐 افتح في Safari» just reopened the app (an installed iPhone app opens its own site's links
  inside itself). Now: link copied to the clipboard + `location.href='x-safari-'+url` (Safari's own scheme, undocumented); if the app is
  still visible 1.5 s later, a yellow note `#mvNote` says: close the app → Safari → paste in the address bar → Share → Add to Home Screen.
- **v2026.12.05.2** (2026-12-05, LIVE with .1): .1 = TrueLoop name + logos + bottom bar pin.
  .2 = iPhone never changes an installed home-screen icon / name (Apple), Android Chrome only via ⋮ «Review app update» (user confirms;
  icon URLs now `?v=2` so Chrome refetches). So the OLD icon (iPhone, standalone, had data when this version arrived → `uues_icon='old'`)
  shows a card «📲 انقل» → `mvPack()` = ONE file `TrueLoop_Ohda_Move_<date>.json` = `TLMOVE1 <len>
` + JSON (data + `settings` +
  photo index) + raw photo blobs → share sheet; a NEW empty icon (`uues_icon='new'`) shows «📥 رجّع ملف النقل» → `mvRestore()` (rsFile).
  Tested in the browser: 3 photos restored byte-identical, settings / signature / receipts back, old JSON backups still restore, EN clean.
- **v2026.10.21.5** (2026-10-21): receipt reader UNDERSTANDS the receipt (he said the biggest number is not always the
  total; .4 took the max). `readReceipt` scores every money figure: words on its line (Total/الإجمالي +4, grand/due/incl.
  VAT/شامل/المستحق +6, mada/card +2, Amount/SAR/المبلغ +2; sub-total/excl −4, VAT-only −4, cash/change/discount −5,
  price/volume/litres −2, phone/No/رقم −6; a label alone on the line above counts for the number below), receipt maths
  (sub+VAT = it +6, VAT = 15/115 of it +4, it = another ×1.15 +2), repeats +1 each (max 3); biggest = +1 tie-breaker.
  → `{amount, alts (by score), sure}`; type = most keyword hits in `RC_TYPES` (now /g, header lines ×2). Card text:
  «دي فاتورة بنزين من ALDREES — الإجمالي شامل الضريبة X» or «مش متأكد… دوس على الرقم الصح» + number chips.
  Tested: 11 sample texts (cash > total, fuel volume, loyalty points 1450, hotel folio, Uber, label on the line above,
  labels lost by OCR, Arabic digits, net+VAT with no total) all right amount + type; card in Chromium, no errors.
  Not tested on a real photo (Tesseract quality). Free, offline after first load — he chose free over Claude API (v.05.10).
- **v2026.10.12.1** (2026-10-12): (1) pinch zoom «zooms and comes back» + the fixed «الإجمالي» bar floated in the
  middle of the screen (a zoomed iPhone page moves fixed bars) → no zoom: viewport maximum-scale=1,user-scalable=no,
  iPhone ignores that so gesturestart/change/end + 2-finger touchmove are preventDefault'ed (except inside #viewer),
  `touch-action:manipulation` (no double-tap zoom), inputs ≥ 16px (no zoom on focus). (2) the row button of an invoice
  already in the list showed 📷 and opened the plain picker → now 📄 and `phCapture()` = the same live scan camera
  (`camScan(onGal)`, «🖼️ من الصور» → #phFile) → `scanSource` editor → `phSave()`; «➕ صفحة كمان» and «استبدال» use it too.
  Tested: old invoice → camera auto-shot → ✓ → saved on that invoice; ➕ page 2 the same way.
- **v2026.10.11.11** (2026-10-11): receipt pages: the receipt FILLS the page (his request): own `newPage()` with 4 mm margin
  (not layPage's 9 mm), no page header any more, ONE tiny 6.5 pt caption line per receipt (`#n label · SAR · date · p x/y`
  + `pg/n` on the first, own note right-aligned RTL), photo = the rest of the page. He still saw black & white photos after
  .9/.10: code path checked (scanner, camera, reader, viewer: no grey anywhere) → most likely an old app version on his
  phone or photos taken before .9 — asked him to check the version in «عن التطبيق».
- **v2026.10.11.10** (2026-10-11): receipt photos in the PDF / preview / print are drawn in COLOUR (he asked):
  `photoCanvas` uses `g.drawImage` (smoothing high); `drawGray` removed. Captions, badges and frames stay black.
  Test: colour photos (A4 + 2 fuel slips) → receipt pages full of colour, form page unchanged.
- **v2026.10.11.9** (2026-10-11): receipt photos are SAVED IN COLOUR as taken (he asked). The scan editor's mode used to
  default to ⚫ black & white (`uues_scanmode` = 'bw'); now `scanMode='color'` at every scan, ⚫ applies to that one scan only
  (not remembered). (Since v.10 the receipt photos are also printed in colour.) Photos saved before
  .9 stay black & white (the colour original was not kept) — re-shoot if colour is needed.
- **v2026.10.11.8** (2026-10-11): he could not see the note line: every invoice gets the PROJECT NAME as its automatic
  remark (voice / typed add → Excel «Remarks»), so the line showed «MODON Jeddah» in small grey text like before. Now a remark
  equal to the project counts as no note: dashed box «📝 ضيف ملاحظة» on its own line under the invoice name; an own note is a
  solid chip «📝 note ✎»; clearing a note puts the project name back; the receipt page prints only own notes.
- **v2026.10.11.7** (2026-10-11): his 3 requests (written by the other account, which hit its session limit before
  publishing; finished, tested and published from the Apple account):
  1. 📝 note per invoice: tap the small line under each invoice (`.rmk`, «📝 ضيف ملاحظة») → inline input → `i.remark`;
     printed under the invoice caption on its receipt page (RTL right-aligned when Arabic).
  2. several pages per invoice: photo keys `id`, `id#2`, `id#3`… (`pageKeys(id)`); viewer has page buttons, «➕ صفحة كمان»,
     «حذف الصفحة دي» (later pages move up); the row button shows `🧾n (pages)`.
  3. receipt pages in PDF / preview: each invoice page on its OWN A4 page; small slips share: tall (h/w ≥ 1.7, fuel /
     card machine) 2 side by side, wide (h/w ≤ .8) 2 one above the other (`photoJobs` groups, `photoCanvas(c,gr,…)`).
  Test (desktop, mobile preset): 7 items with A4 / tall / wide / 2-page photos → form + 6 receipt pages at 2480×3496,
  note typed by real clicks saved + shown, add page via the scanner (✓ تمام) and delete page 1 → page 2 moves up, no console errors.
  Note: the weekly backup overlay `#bkOv` covers the screen in a fresh test profile — set `localStorage.uues_bk` first.
- **v2026.10.11.6** (2026-10-11): on his iPhone the live camera never outlined the paper (the bright-blob `scanFind`
  fails on a white table / with a hand on the receipt). New `edgeFind(g,w,h,cand)` (no library): blur → Sobel with
  edge direction → threshold (top 9 %, capped at 26 so faint white-on-white edges stay) → Hough where each pixel votes
  only ±8° around its own direction (print stops drowning the edge) → 2 groups of lines ±25° → best quad (edge support
  ≥ .35 min / .55 mean, score mean²·√area) → each side refit through its edge pixels (weighted) → corners.
  `findPaper(g,w,h,strict)`: the blob guess is kept when its 4 sides lie on edges (more precise), else edgeFind;
  live camera (strict) accepts nothing else, a photo falls back to the blob. ~55–95 ms on a 320 px frame (desktop).
  Synthetic test (corner error px at 1280): white/light/dark/wood/other white objects/hand on dark or white table all
  5–11 px; paper only 7 grey levels brighter than the table = not found. Fake-camera flow auto-shot correctly.
  OpenCV.js was tried and dropped (froze the tab > 90 s).
- **v2026.10.11.5** (2026-10-11): he wanted the iPhone's own scanner (Notes / WhatsApp) — a web app can NOT open
  VisionKit, and he refused the $99 App Store route. So «📄 سكان الفاتورة» now opens an in-app live camera `camScan()`
  (getUserMedia, ideal 3840×2160, rear): every 200 ms `scanFind(...,strict)` outlines the paper on screen; ⚡ auto shoots
  after 6 steady frames (`uues_camauto`), ✋ manual = shutter; «🖼️ من الصور» opens the picker inside the tap. The frame
  goes to `scanSource()` (the old scanDoc editor, corners pre-set) with ⚫ B&W / 🎨 colour (`scanMode`, `scanWarpColor`).
  Reader fixes: thin white frame after the warp (table sliver confused Tesseract) and `ocrRead` enlarges pictures
  < 1500 px wide ×2.5 max with a white margin (fixed «50.50» read as «50»). Known limit: coloured stripes at the paper
  edge (e.g. a red header) fall outside the auto crop → drag the dots. Tested with a fake camera (canvas captureStream).
- **v2026.10.11.4** (2026-10-11): he said the scan looked bad and the 📷 of an OLD invoice skipped it. Fixes:
  photo kept up to 3200 px, output up to 3200 px / 7 MP (was 2000 / 1600 → long receipts came out ~700 px wide);
  `scanClean()` = local paper level (max-filter + blur on a /150 grid) → divide → shadows gone, ink ×1.35, ≥232 → white;
  `#phFile` (row 📷) now goes through `scanDoc` too. Test photo 3024×4032 with a hand shadow: old = half black, new =
  clean white page 1183×2374, OCR read 168.94 / date / merchant in 3 s.
- **v2026.10.11.3** (2026-10-11): he said the scanner did not show on his iPhone. `scanDoc` used to SKIP the editor
  silently when `createImageBitmap(file)` failed → now falls back to a plain `<img>` (`loadImg`) and only skips with a
  toast. Button renamed «📄 سكان الفاتورة». If it still doesn't show, ask him for a screenshot of «عن التطبيق» (version).
- **v2026.10.11.2** (2026-10-11): 📄 in-app document scanner (no library) for every photo/pasted picture before the
  reader: `scanDoc(file)` → `scanFind` (Otsu threshold on a 360-px copy, biggest bright blob, corners by x±y extremes;
  falls back to a 4 % inset) → `#scanOv` editor with 4 draggable handles («✓ تمام / الصورة كاملة / إلغاء») →
  `scanWarp` (own homography + bilinear, max 1600 px, grayscale + 2–98 % contrast stretch). Tested: corners found within
  ~6 px on a 12°-tilted receipt; drag changes the crop; «إلغاء» adds nothing. PDFs skip the scanner. iOS also has
  «مسح المستندات» inside the Files picker → its PDF now works too.
- **v2026.10.11.1** (2026-10-11): 📋 paste + PDF receipts. `#pasteBtn` → `navigator.clipboard.read()` (iOS shows «لصق»);
  a normal paste anywhere with a picture/PDF also works (`document` paste listener); all go to `takeReceipts(fs)` → `ocrQ`.
  `#ocrFile` accepts `application/pdf`: `pdfReceipt()` = pdf.js 3.11.174 from cdnjs — the WORKER MUST be fetched and started
  from a blob (a cross-origin worker hangs) and pages are rendered with `intent:'print'` (display intent uses
  requestAnimationFrame and stalls when the page is hidden); first 3 pages → one picture; the PDF's own text is used instead
  of OCR when it has text. Hotel chain names + «Room charge / nights» added to `RC_TYPES` Hotel. iOS can't put a web app in
  WhatsApp's share menu (no share_target on iOS) — copy/paste is the shortest way.
- **v2026.10.10.1** (2026-10-10): receipts one after another + ONE PDF. `#ocrFile` takes many photos (queue `ocrQ`,
  each read + confirmed, «تخطّي»), then `ocrNext()` bar «📷 صوّر اللي بعدها / 📎 الملف كله». `receiptNums(c)` = 1..N in form
  order for photographed invoices → «#n» in the form Remarks, black «#n» badge on each receipt page, «🧾n» on the row button,
  counter `#rcptBar`. Pages are now JPEG (`makePages`, `f.w/f.h`) and `buildPdf()` writes one real PDF (one A4 JPEG per page,
  checked with PyMuPDF: valid, not repaired); «👁️ عرض» → «📤 ابعت PDF» / «⬇️ حفظ PDF» send that single file.
  Receipt reader learned material shops (`RC_TYPES` 'Material'). Test server: port 8765 may be taken by another session →
  `E:\Work\Automation_Tools\petty_cash_app\savesrv_8767.py`.
- **v2026.10.06.2**: his iPhone showed Safari «FetchEvent.respondWith received an error: Returned response is null»
  — the old «حدّث» deleted ALL caches, then the network failed, and the SW answered `caches.match()` = undefined.
  Now `sw.js` never answers empty (saved page → built-in «النت مش واصل» page), caches only ok/basic pages,
  and `hardUpdate()` checks the network first and no longer deletes caches. NEVER tell him to clear Safari
  website data — that deletes his custodies (localStorage).
- **v2026.10.06.1**: .10 never went live — GitHub Pages build failed on GitHub's side («job was not acquired by
  Runner»); check `gh run list --repo elsaiedharfoush14/uues-petty-cash` after a push, rerun if it failed.
  In-app mic on iPhone: iOS speech has no ar-EG → `micLang` = ar-SA on iPhone (and fallback on
  «language-not-supported»); other mic errors are shown with their code instead of a silent «on» mic.
  His earlier success was the iOS KEYBOARD mic (text with ‎ marks) + «ضيفها», not the in-app mic.
- **v2026.10.05.10** (his picks 1,2,3,5,6 of my suggestions):
  ✍️ signature pad in ⚙️ (`sigOpen`, trimmed PNG in data `o.sig` → backups carry it) drawn on `sigPart` + Excel `ids.sig`;
  🧾 receipt photos (IndexedDB `PDB`) as extra A4 pages after each form, 2 per page, grayscale (`photoJobs`/`photoCanvas`);
  📅 `item.date` per invoice: voice «… يوم 3» / «امبارح …» (`parseItems` markers → `dd`, `splitDates`, `itemDate`), date chip
  with native picker on each row, manual-add date, form/Excel Date column uses it, items sorted by date inside a type;
  a lone «يوم 30» with no invoices still sets the custody date (old behaviour);
  📷 receipt reader = Tesseract.js 5.1.1 from jsdelivr (eng+ara, ~10 MB first time, he CHOSE free over Claude API) →
  `readReceipt()` (total/type/date/merchant) → editable card → item + photo; 💾 weekly backup screen `#bkOv`
  (`uues_bk` > 7 days, «بعدين» = `uues_bk_snooze` today) → `bkBtn` share sheet. He declined Google-Drive auto backup.
- **v2026.10.05.9**: .9 = install QR `qr-install.png` (→ `…/?i=1`, made by
  `E:\Work\Automation_Tools\petty_cash_app\qrgen.py`, verify with jsQR) in About + A4 poster (`qrPosterCanvas`);
  `?i=1` opens the `#getApp` page (Android: native `beforeinstallprompt` button; iPhone: Apple allows no install
  button → steps + arrow to Safari's share button; in-app browser: open in Safari/Chrome + copy link).
  He wants ONLY the UUES logo in colour in printed output (picture/PDF + Excel use `LOGO`); the rest stays B&W.
- .8 = PDF + «👁️ عرض» are now canvas pictures (see Exports).
- (earlier) **v2026.10.05.7** (.6/.7 = HE USES AN iPHONE: iOS dictation wraps numbers in invisible bidi
  marks «‎280‎» → `cleanSpeech()` in `normDigits` (NFKC, drop \p{Cf}, Persian digits, «فندق280» split); «ما فهمتش»
  shows unknown char codes [U+…] — ask him for a screenshot of it) (tag `v2026.10.05-stable` = .2; .3–.5 = voice-add fix in a custody:
  no preview — «ضيفها» (button or said, `ADD_CMD` regex) adds at once with «تراجع»; and when the custody mic
  STOPS (tap, or the phone ends it) the box is added automatically (`mic(...,after)`; ✕ / abort = no add).
  Lesson: he tests on a real Android phone, where the mic stops after pauses — test that path (onend), not only
  a happy-path mock, and click through the real UI (العهد ← custody ← اتكلم) before saying it works.
  He said «نثبت على كده» — change nothing unless he asks; when he asks, keep every feature below working.
- Live: https://elsaiedharfoush14.github.io/uues-petty-cash/ — repo `elsaiedharfoush14/uues-petty-cash` (public),
  GitHub Pages from `main` / root. Shared with colleagues; every push reaches all of them.

## Files
| File | What |
|---|---|
| `index.html` | the whole app (HTML + CSS + JS, ~2000 lines). `LOGO` / `NAME` base64 consts = official form images |
| `sw.js` | service worker, `CACHE='uues-pc-vN'`; `version.json` is never cached |
| `version.json` | `{"v": APP_VER}` — the app shows a green «فيه تحديث» bar when it differs from `APP_VER` |
| `exceljs.min.js` | Excel export (lazy-loaded) · `jsQR.js` QR scanner (lazy) |
| `logo-full.png`, `logo-mark.png` | United Utilities logo (header, About, splash) |
| `icon-*.png`, `apple-touch-icon.png`, `maskable-512.png` | app icon = the ORIGINAL UUES icon (he rejected a new one) |
| `og-image.png` | WhatsApp link preview |
| `UUES_Ohda_App.zip` | old package — intentionally NOT tracked |

## Release procedure (always all three, then push)
1. `const APP_VER='YYYY.MM.DD.N'` in `index.html`
2. `version.json` → same value
3. `const CACHE='uues-pc-vN'` in `sw.js` → N+1

Commit, `git push origin main`, then poll `https://elsaiedharfoush14.github.io/uues-petty-cash/version.json` until the
new value is served (~1 min). Commit email: `332831565+elsaiedharfoush14@users.noreply.github.com`.
On Windows refresh PATH first: `$env:Path = [Environment]::GetEnvironmentVariable('Path','Machine') + ';' + [Environment]::GetEnvironmentVariable('Path','User')`.
Creating new public repos/sites needs his explicit OK; pushing updates to this repo is routine.

## App structure (index.html)
- **Splash** (once per launch) with tagline «سجّل عهدتك بصوتك… والباقي علينا» + signature; **first-run tour** (3 slides, `uues_tour`).
- **4 tabs** (bottom bar): `home` (year total, stats, smart reminders, 💰 cash balance, insights chart, by-project,
  latest), `listView` (search + filter الكل/لسه/اتسلمت, Excel/PDF for all), `addView` (voice card, «جرّب بالمثال»,
  manual form), `aboutView` (version + update, language, ⚙️ settings: meal allowance + projects, credits
  «م. السيد حرفوش / Eng. Elsayed Harfoush», changelog, backup / restore / 📷 QR import, share, install help).
  Sub-pages `sheet` (one custody) and `newView`; phone back button works (history state).
- **Voice**: Web Speech API, `ar-EG` (or `en-US` in English). Mic keeps listening across pauses until tapped;
  Android duplicate-phrase fix. Parser: `parseItems` (Egyptian number words, «سبعة وسبعين واتناشر»=77.12),
  `extractDates` (من/لحد/لـ/للنهاردة/امبارح/أول الشهر/الشهر اللي فات/month names/«from … to …»).
- **Money**: meals = days × meal rate (`RATE` from settings, per-custody `c.mealRate`). Cash balance =
  receipts ledger (`o.receipts`) − total spent → >0 «معاك للشركة» (Debit), <0 «ليك عند الشركة» (Credit).
  `c.advance` per report → Excel/PDF «Less Advance Received».
- **Language**: page is written in Arabic; English via `EN{}` dictionary + MutationObserver; texts with numbers use
  `tr(ar, en)`. **Every new Arabic UI string needs an `EN` entry.** Switch = `setLang()` → reload.
- **Storage**: `localStorage` key `uues_pc_v1` = `{name, custodies{}, projects{}, receipts{}}` on each phone only;
  receipt photos in IndexedDB. Backup = JSON file; import also via `#import=<base64url JSON>` link / in-app QR scan.
  Nobody (including Claude) can read a phone's data — ask for a backup file.
- **Exports**: `exportXlsx(id?)` (one custody, or all + `Summary` + `Advances` sheets);
  PDF / preview: `custodyCanvas(c)` / `summaryCanvas(list)` DRAW the form on a 300-dpi A4 canvas (`drawTable`
  helper, sizes in mm, `fit` shrinks a cell's font, rows grow for wrapped text, `layPage` scales a too-long page
  to fit) → `makePages()` PNG files → «🖨️ PDF» = `printFiles()` puts the PNGs in `#printArea` (@page margin 0,
  img width 100%, one per page) + `window.print()`; «👁️ عرض» = `#pvOv` overlay with Share (navigator.share
  files → WhatsApp / Print / Save Image on iPhone), Print / PDF, Save. Replaced the old HTML print because it
  overflowed the page on iPhone. **The form part stays black & white (no fills); RECEIPT PHOTOS are printed in COLOUR since v.10 (his request)** (grayscale logos via `grayImgs()`), same
  layout as the original UUES form, thick frame. Test: `makePages(...)` → POST blob to savesrv → view PNG;
  print check = HTML with the same print CSS + PNGs → headless Edge `--print-to-pdf` (own --user-data-dir) → page count.

## Testing (Windows PC, tools in `E:\Work\Automation_Tools\petty_cash_app`)
- `python savesrv.py` → serves this folder on http://localhost:8765 and saves `POST /save?name=x` bodies to `out\`.
- Built-in browser, mobile preset (375×812). Mock `SpeechRecognition` / `getUserMedia` (no real mic or camera).
  Set `sessionStorage.uues_sp='1'` and `localStorage.uues_tour='1'` to skip splash/tour.
- Excel → PNG: `xl2png.ps1 -xlsx file -outDir dir` (Excel COM + PyMuPDF; no LibreOffice on this PC).
- PDF → PNG: capture the DOM after clicking a PDF button (with `window.print=()=>{}`), POST it, then
  `html2pdf.ps1 -html file -outDir dir` (headless Edge).
- Before publishing: no console errors, English mode has no Arabic left (except the language switch / names),
  totals re-computed by hand.

## History (short)
2026-10-03 first publish → new look, spoken dates, mic fixes, QR import of old custodies (from the earlier
claude.ai artifact app). 2026-10-04 tabs, AR/EN, cash balance, logo, insights, reminders, tour, settings,
summary share, Excel form frame. 2026-10-05 PDF printing (one / all), black & white output.
