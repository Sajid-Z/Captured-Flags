# Tr3at — Analysis

## Prompt
"Yeamin bhai is waiting to give you a treat in this restaurant, find the restaurant." Flag: DUCTF{Restaurant_Name}
User hint: Yeamin lives in Berlin, Germany.

## Image (IMG-20260524-WA0424.jpg, WhatsApp, 2026-05-24)
- No EXIF GPS (WhatsApp-stripped).
- Santolín bottled water (Spanish brand, Burgos) → restaurant almost certainly in Spain.
- Beachfront terrace, sea + sand behind, bougainvillea, large white multi-storey hotel on the right.
- Strawberry frappé/cocktail on navy coaster, dark rattan chairs, white table.

## Leads
- [ ] Reverse image search (Google Lens/Yandex)
- [ ] Spanish beach (Mallorca/Ibiza/Canaries/Costa) hotels with white block facade

## KEY FINDING — identity
- User: full name **Yeamin Kaiser**, ex-CSEDU (Univ. of Dhaka), lives in Berlin. Same as challenge author "Kaiser".
- cphof.org/profile/icpc:Yeamin%20Kaiser → DU_Kronos (ICPC WF 2023, 124th), Codeforces handle "Kaizer".
- Co-author DS-Span paper (arXiv 2511.17419).
- Reverse image (Yandex/Baidu) → no exact hit. Headless Lens blocked.
- GitHub Kaizer-13 = "Yeamin Kaiser" (no travel info in repos).
- Crops (top/background, bottle side, table) → Yandex + Baidu: no exact match (only generic cocktail/water look-alikes).
- Headless Google Lens → redirected to google.com home (blocked). Bing upload produced nothing useful.
- Photo is at a SEA beach (horizon + sand + rocks) — not Berlin; Berlin = where Yeamin lives, photo likely a holiday in Spain (Santolín = Spanish HORECA water, Burgos).
- NEXT: manual Google Lens in a real browser on full image + crop_background.jpg (Lens indexes Google Maps review photos).
- User gave FB: facebook.com/Yeamin.Kaiser.3.14159265358979 → logged-out view (curl, crawler UA, headless Chrome; /photos, /about_places) = "This content isn't available" / login wall. Needs logged-in view.

## Session 2026-10-26
- Label zoom: "SANTOLÍN manantial, 500 ml, AGUA MINERAL NATURAL" — no venue-specific print.
- Hand in photo = woman (long nude nails) → photographer likely Yeamin's companion, not Yeamin.
- Web search for Yeamin + Spain/Mallorca/Ibiza → nothing.
- sherlock (yeaminkaiser/Kaizer13/yeamin_kaiser): only generic/false-positive hits (TikTok, Telegram, AllMyLinks unverified).
- Codeforces "Kaizer" handle = unrelated Ukrainian user.
- Blocker: FB/IG/Google Maps contributions need logged-in browser; Google Lens needs a real browser.
