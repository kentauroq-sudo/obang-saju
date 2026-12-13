# Obang 오방 — Korean Saju Couple Compatibility

**Obang — Korean Saju, designed in Korea.**

A static sample website for English-speaking K-drama / K-pop fans: enter two
birth dates and read a free three-pillar (년주·월주·일주) couple
compatibility (궁합) reading, presented as cards in a completely Korean
traditional design — hanji paper background, obangsaek (오방색) five colours,
dancheong (단청) pattern bands, a red dojang (도장) seal, and myeongjo serif
headings. No Chinese or Japanese motifs.

## Run it

No build step, no dependencies. Either:

- Open `index.html` directly in a browser, or
- Serve the folder: `python3 -m http.server 8000` then visit
  `http://localhost:8000`

Fonts load from Google Fonts (Noto Serif KR + Inter) with serif/sans
fallbacks if offline. Everything else is self-contained in the single file.

## What the free reading shows (all as cards)

- Each person's three pillars — year, month, day — with hanja, hangul,
  element colours, animal, and the day master (일간) marked
- Day master relation card (상생 generating / 상극 controlling / same element)
- Spouse palace (배우자궁, day branch) harmony/clash card (육합·삼합·충)
- Year branch and month branch relation cards
- Five-element distribution for both charts, including missing elements
- Strengths and friction cards
- A stage label — **Strong match** or **Growing match**. There is
  deliberately **no numeric compatibility score**.

Birth time fields are shown in the form but marked as a credit feature; they
are only used by the full four-pillar section.

## Calculation notes (sample engine)

- Day pillar: unbroken 60-day sexagenary cycle anchored at
  **2000-01-01 = 무오일 (戊午)**.
- Year pillar: turns at Ipchun (입춘, approx. 4 February), not 1 January.
- Month pillar: solar-term boundaries approximated by fixed dates. This is
  labelled as an approximation on the page; births within a day of a solar
  term may shift month pillar in the production engine.
- Basis stated on the page: Korean manseryeok (만세력) tradition / KASI
  lunisolar and solar-term data.
- Three-pillar limitation (no 시주 without birth time) and
  "for entertainment purposes only" disclaimer are shown on the page.
- Birth dates never leave the browser in this sample.

## Credit model

- Balance shown in the header, stored in `localStorage`
  (`obang_credits`), starting at **3 free credits**.
- Unlocked sections persist in `localStorage` (`obang_unlocked`).
- Deep sections and prices:
  - Full four-pillar reading with birth time — **5 credits**
    (validates both birth times before charging)
  - Love timing — **5 credits**
  - Conflict patterns — **3 credits**
  - This year's fortune together — **5 credits**
- Unlocking deducts credits and reveals template-based content.
- Insufficient balance opens the pricing modal.
- Pricing modal packs: **$4.99 / 10 credits**, **$9.99 / 25 credits**,
  **$19.99 / 60 credits**. Payment is **not connected** in this sample —
  choosing a pack adds demo credits to the browser only, and the modal says so.
- A "Reset demo credits" button in the footer restores the starting state.

## TODO before this is a real product

1. **Payment**: connect a real checkout (e.g. Stripe / Paddle / Lemon
   Squeezy for overseas buyers), server-side credit ledger, refunds policy,
   tax/VAT handling. Credits must not live only in `localStorage`.
2. **Manseryeok engine**: replace the sample calculation with a verified
   library — candidates already cross-checked 9/9 against each other on
   2026-12-13: npm `manseryeok` (yhj1024, MIT; ten gods / luck pillars
   built in, assumes KST input) and `@fullstackfamily/manseryeok`
   (urstory, MIT; overseas birth via `utcOffsetMinutes` + longitude).
   Exact solar-term instants instead of fixed-date approximation.
3. **Correction policy decision**: fix one true-solar-time (진태양시)
   correction policy as a product decision and disclose it on the report —
   the two candidate engines default to opposite settings (correction OFF
   vs −32 min ON), which changes the hour pillar in many charts and the
   day pillar near midnight. Overseas birthplace/timezone/DST handling
   belongs to the same decision.
4. **Validation set**: 20+ known charts including solar-term boundary,
   DST-period, and near-midnight births, checked against an independent
   manseryeok before launch.
5. **Demand validation first**: email capture / landing test in K-fan
   communities and a pre-set stop criterion before building accounts or an
   app. Name availability (domain, SNS handles, Etsy shop name, trademark)
   is not yet confirmed for "Obang".
6. English copy review by a native speaker; fixed glossary for saju terms.
