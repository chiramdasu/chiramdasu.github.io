# Ollullo Portal — Verification & Validation Checklist

Explicit checkpoints only. Statuses: Verified in source / Verified by math / Verified by run / Standing rule / Open / Owner's hand.

| # | Area | Checkpoint | Status |
|---|------|-----------|--------|
| 1 | Home | Home contains only: wordmark, headline "ollullo — anyone home? we're here, drop your doc", upload box, one price line, Register/Sign in corner links, footer with Home + Track only | Verified in source |
| 2 | Home | No "How it works" view, link, or text anywhere | Verified in source (0 occurrences) |
| 3 | Home | No Sample Report view or link anywhere | Verified in source (0 occurrences) |
| 4 | Home | No "Grand Mega Audit", "83 checks", or "ollullo check" wording on any public screen | Verified in source (0 occurrences) |
| 5 | Home | Price line reads exactly "$0.01 per core page · $5 minimum per order · standard pages free · all academic checks · pay by UPI, save 10%" | Verified in source |
| 6 | Registration | Country dropdown appears before the University/Institution field | Verified in source |
| 7 | Registration | State disabled until country chosen; University disabled until state chosen | Verified in source |
| 8 | Registration | Changing country resets state + university; changing state resets university | Verified in source |
| 9 | Registration | University list always ends with "Other — type it", revealing a text field | Verified in source |
| 10 | Registration | Non-university email (Gmail/Yahoo/Hotmail) rejected with a plain error; university-domain email only | Verified in source |
| 11 | Registration | Mobile OTP: 6 digits, beta test code shown, 30-second resend timer, wrong code errors | Verified in source; real SMS not connected (beta simulation) |
| 12 | Upload | Accepted formats: PDF, Word (.docx), RTF, Notepad (.txt) | Verified in source |
| 13 | Upload | PDF page count exact, from per-page text extraction in the browser | Logic verified on demo; real-PDF upload not runtime-tested in sandbox — owner's first upload is the live test |
| 14 | Upload | DOCX/RTF/TXT pages estimated at ~500 words/page and labeled as an estimate | Verified in source |
| 15 | Upload | Every page classified core or standard, with a reason shown | Verified on demo document |
| 16 | Upload | Standard pages free: title page, contents, lists of tables/figures, references/bibliography, appendices, declarations, acknowledgments, blank pages | Verified on demo document |
| 17 | Upload | Demo document result: 142 total pages, 118 core, 24 free, $5.00 | Verified by run |
| 18 | Upload | Unparseable file produces a plain in-page error, never a silent failure | Verified in source |
| 19 | Pricing | Price = core pages × $0.01 | Verified by math |
| 20 | Pricing | Minimum $5.00 per order | Verified by math |
| 21 | Pricing | Friend coupon credit applied before the UPI discount | Verified in source |
| 22 | Pricing | $5 minimum applied before the UPI discount: $5.00 by UPI = $4.50 | Verified by math |
| 23 | Pricing | 830 core pages = $8.30; by UPI = $7.47 | Verified by math |
| 24 | Payment | No payment method shown or selectable during registration or upload; payment only after order confirmation | Verified in source |
| 25 | Payment | UPI first and largest; Zelle, Cash App, PayPal under "or pay another way"; no alternative pre-selected | Verified in source |
| 26 | Payment | One QR per order, generated in the browser, encoding payment link with placeholder UPI ID, INR amount, order ID as transaction reference; regenerates per order | Verified in source; QR drawing depends on CDN library loading live |
| 27 | Payment | QR label verbatim: "TEST QR — placeholder UPI ID [set at go-live]. Do not send real money to this test code." | Verified in source |
| 28 | Payment | UPI panel shows USD total and INR amount; conversion labeled as an example rate (83.50) for the smoke test | Verified in source |
| 29 | Payment | UTR / transaction ID entry field present in the UPI panel | Verified in source |
| 30 | Payment | No card payment wording anywhere on any screen | Verified in source (0 occurrences) |
| 31 | Payment | Switching payment method recalculates all totals and regenerates the QR | Verified in source |
| 32 | Payment | Real handles (UPI ID, PayPal link, Cash App $cashtag, Zelle) are labeled placeholders "[set at go-live]" — none invented | Verified in source; real handles = Owner's hand, open |
| 33 | UPI discount | Flat 10% off when paying by UPI | Verified by math |
| 34 | UPI discount | Summary with UPI selected shows original total struck through, "UPI discount (10%)" line, final total | Verified in source |
| 35 | UPI discount | QR and payment link carry the discounted amount, never the pre-discount amount | Verified in source |
| 36 | UPI discount | Gold "UPI −10%" badge on the UPI panel | Verified in source |
| 37 | Coupon | Code format FRIENDS4EVER+ + random token in 4-4-2 groups, characters excluding I, O, 0, 1 | Verified in source |
| 38 | Coupon | No code before first review completes: confirmation and in-review Track show locked teaser only, no code, no copy button | Verified in source (defect found and fixed) |
| 39 | Coupon | Full code + copy button only in the completed state on Track (demo order OLL-BETA-1001) | Verified in source |
| 40 | Coupon | Value: free 830 core pages, one friend, one order, redeemed at pricing | Verified in source |
| 41 | Delivery | Results to the registered university email only; no report download, no in-browser report anywhere | Verified in source |
| 42 | Delivery | Track shows status only, on a 4-step timeline | Verified in source |
| 43 | Delivery | Placed order returns an order ID (OLL-BETA-####) that Track can look up | Verified by run on demo orders |
| 44 | Design | Palette: blue #1877F2 primary, gold #FFC72C accent only, black #0F1419 wordmark/headings, white dominant | Verified in source |
| 45 | Design | Gold never carries small text; blue buttons carry white text | Verified in source |
| 46 | Design | Old green/teal brand colors fully removed | Verified in source (0 occurrences) |
| 47 | Review engine | Every in-text citation has a matching reference entry and vice versa — two-way sync, zero orphans | Standing rule — applied to every review |
| 48 | Review engine | Reference list in APA 7 alphabetical order, including the same-author rule | Standing rule |
| 49 | Review engine | Definitions are 50 words or fewer | Standing rule |
| 50 | Review engine | Required components present: problem background, purpose, research question, significance, literature review, methodology, results/discussion, appendices | Standing rule |
| 51 | Review engine | Grammar pass completed | Standing rule |
| 52 | Review engine | Dashes and hyphenated compounds checked against APA / Purdue OWL guidance | Standing rule |
| 53 | Review engine | Attribution audit: sources credited, never presented as the student's own creation | Standing rule |
| 54 | Review engine | Repeated 8-word sequences counted and classified: legitimate restatement vs unexplained duplication | Standing rule |
| 55 | Review engine | Sentence-length variation (burstiness) measured; low-variation windows counted | Standing rule |
| 56 | Review engine | Repeated 3-word phrase ratio measured | Standing rule |
| 57 | Review engine | Sentence-level originality flags counted; a concern requires two independent signals, never one | Standing rule |
| 58 | Review engine | Claims calibrated to evidence (hedging sized to proof) | Standing rule |
| 59 | Review engine | Hype-word census zero: clearly, highly, greatly, significantly, very, really, actually | Standing rule |
| 60 | Review engine | Wordy-frame census zero: "in order to", "despite the fact that", "due to the fact that" and kin | Standing rule |
| 61 | Review engine | Mean sentence length ≤ 30 words; sentences over 40 words listed by name as the trim watch-list | Standing rule |
| 62 | Review engine | Reader-engagement markers counted | Standing rule |
| 63 | Review engine | Signposting counted in 8 categories: referring back, pointing forward, contrasting, emphasizing, sequencing, reformulation, deduction, concession; empty categories reported as clarity opportunities | Standing rule |
| 64 | Review engine | Privacy gate: document never sent to any external detector, summarizer, or AI service; no text retained for training | Standing rule |
| 65 | Deployment | Portal committed in site repo at /check with CNAME reading ollullo.com | Done locally (commit 6458222) |
| 66 | Deployment | GitHub push of that commit | Open — no working GitHub credential path on this machine |
| 67 | Deployment | DNS: A @ → 185.199.108.153 / 109.153 / 110.153 / 111.153; CNAME www → chiramdasu.github.io; parked/forwarding presets removed | Open — owner's hand at Squarespace; live check 2026-11-25: domain not resolving |
| 68 | Deployment | HTTPS on ollullo.com after DNS + push land | Open — follows 66 and 67 |
