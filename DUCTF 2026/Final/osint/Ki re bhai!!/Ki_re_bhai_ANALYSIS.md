# Ki re bhai!! — Analysis

## Given
- No files. Desc: hidden where people won't look; explore "recent trends, posts, event page, and blogs"; examine images; hint in name "Ki re bhai!!" (Bangla: "What's up bro!!").
- Author: Tauseef (discord tauseef_01, DUCTF organiser)

## Checked (nothing found)
- ductf.com rCTF client config / OG banner / favicon (exif, strings, zsteg) - clean
- S3 uploads bucket - listing denied
- Discord (token from creds.txt, read-only): announcements, general, memes, welcome, resources, writeups, rules
  - #rules contains zero-width-char stego (prob. Giveaway chall, not this one); topic DUCTF{Let_the_games_begin}
  - #memes: tauseef_01 Pablo meme (22 Oct), txr_deathmark "ভাই going দিলাম তো, এবার ফ্ল্যাগ দেন? 💀" (= "Bhai I clicked GOING, now give flag?") -> points to FB EVENT page; "per post e 100ta react dile flag dibo"
  - images: no stego found
  - Ticket channels: Missing Access
- ductf-quiz-platform.vercel.app: SPA, needs login, no blog
- Facebook page: https://www.facebook.com/cseduic (CSEDU Informatics Club, 1.1k followers) - posts/events require login

## Next
- Need logged-in browse of FB page cseduic: DUCTF 2026 event page (cover photo, description, discussion posts), recent posts/photos -> look for tiny text/details in images; "Ki re bhai" meme post.

## Session 2 (2026-10-26) — FB event page, logged out
- Event 1042252312177519 is readable logged out with a crawler UA (curl -A Googlebot / Twitterbot).
- Event posts: 1047913774944706, 1063962533339830 (mock started), 1065727026496714, 1066421459760604 (main contest tomorrow, 4 photos), 1067129086356508 = LAST post (created 1792956596 = 2026-10-25 19:29 UTC).
- Last post = "#appreciation Big Shoutout to Our DUCTF 2026 Problem Setters" (11 names, first 4 end in "Bhai" -> name hint "Ki re bhai"?). Comments off.
- Its single photo: fbid 122148893726072813, CDN file 862068079_122148893732072813_2981152746510508236_n.jpg; alt "May be an image of one or more people and beard".
- Logged out, only a 200x200 version is served (og:image with Twitterbot UA) -> files/lastpost_thumb_200.jpg (man in a kurta in front of a wood/grass-panel wall). The lookaside crawler endpoint returns the event cover (DUCTF banner) instead; that banner is clean.
- BLOCKER: need the full-res photo (logged in) to look for the hidden detail.

## Session 2b — logged in (cookies c_user/xs/datr/sb in ~/.fb_cookie; must use web.facebook.com, www redirects)
- Last post = problem-setters shoutout, 11 photos (set pcb.1066421459760604), all saved to files/setters/01..11 at max resolution (headless Chrome + CDP, tools in scratchpad/tools/walk.py).
- Photo 01 (fbid 122148893726072813) is 200x200 even logged in; shows "6h" while others show "23h" -> added/swapped later. Nothing visible in it.
- Photo 03 (fbid ...869204, red pattern) labelled "AI content"; FB alt "beard and text". Dot grids are full (decorative); white hairlines are design. Dark background clean.
- Photo 05 (fbid ...868412, sunglasses) FB alt "May be an image of text"; sunglasses reflection = blurry outdoor scene only.
- Photo 02 jacket sleeve = "DEUTSCHLAND" (clothing). Photo 06 notebook = no readable flag.
- Caption: no mentions, no zero-width/homoglyph chars; only hashtags. Scrambled "tnseSopo..." string = FB anti-scrape timestamp obfuscation.
- EXIF stripped by FB on all photos; no DUCTF strings.
- Still unsolved.

## Session 3 (2026-10-26) — KEY FINDING
- Re-checked the discussion tab: the last post is still the #appreciation problem-setters post (set pcb.1066421459760604, 11 photos). The caption has nothing hidden in it.
- Photo 04 (files/setters/04_859939711.jpg, guy in a light-blue jacket in a snowy forest) has small black text written diagonally (~52°) in the tree branches at the top right (x≈640-960, y≈20-320).
- Cropped, enlarged and rotated -> files/flag_crop_photo04.png
- Reads: DUCTF{L00k_C4r3Fu11y} (the "oo" is most likely zeros; lowercase k)
