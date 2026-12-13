# Obang 오방 — Korean Saju Couple Compatibility

**Obang — Korean Saju, designed in Korea.**

A static sample website for English-speaking K-drama / K-pop fans: enter two
birth dates, see both three-pillar (년주·월주·일주) charts and the match
stage, then leave an email to open the full couple compatibility (궁합)
reading — every section as cards in a completely Korean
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

## What the reading shows (all as cards)

Teaser, shown immediately after the two birth dates are submitted:

- Each person's three pillars — year, month, day — with hanja, hangul,
  element colours, animal, and the day master (일간) marked
- A stage label — **Strong match** or **Growing match**. There is
  deliberately **no numeric compatibility score**.

Then an email prompt. Entering a valid email reveals the full reading, all
as cards:
- Day master relation card (상생 generating / 상극 controlling / same element)
- Spouse palace (배우자궁, day branch) harmony/clash card (육합·삼합·충)
- Year branch and month branch relation cards
- Five-element distribution for both charts, including missing elements
- Strengths and friction cards
- Full four-pillar reading (사주 전체) using both birth times — if the times
  are missing, the card says to enter them and read again
- Love timing (연애운 시기), conflict patterns (갈등 패턴), and this year's
  fortune together (올해 운세) cards

Birth time fields are optional; they are only used by the full four-pillar
section.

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
- Birth dates never leave the browser in this sample. The email is
  stored only in `localStorage` (`obang_email`) and is not sent to or
  stored on a server; the page says so at the email prompt and in the footer.

## Email-gate model

- No accounts and no per-section gating: the teaser (both three-pillar
  charts + stage label) is shown first, then one email prompt.
- A valid email reveals **all** remaining sections at once — day master
  relation, spouse palace, year/month branches, five-element distribution,
  strengths/friction, and the four deeper sections (four pillars, love
  timing, conflict patterns, yearly fortune).
- An invalid email shows an inline error and reveals nothing.
- The email is stored only in `localStorage` (`obang_email`) in this sample,
  so returning visitors see the full reading straight away; a "Use a
  different email" button clears it and brings the prompt back.
- The page states plainly that the email is not sent to or stored on a
  server in this sample.

## TODO before this is a real product

1. **Email capture backend**: connect a real email service (double opt-in,
   consent wording, privacy policy, unsubscribe) so the gate actually
   collects addresses; until then the sample disclosure — email stored only
   in this browser, not sent to a server — must stay on the page. Decide
   what, if anything, is ever sold on top of the free full reading.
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
5. **Demand validation first**: the email gate is the demand test — measure
   teaser → email conversion in K-fan communities against a pre-set stop
   criterion before building accounts or an app. Name availability (domain, SNS handles, Etsy shop name, trademark)
   is not yet confirmed for "Obang".
6. English copy review by a native speaker; fixed glossary for saju terms.
