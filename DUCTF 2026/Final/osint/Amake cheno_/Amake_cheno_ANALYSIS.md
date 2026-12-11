# Amake cheno? — Analysis
## Desc
- Author mithunvoe, no files. "Kabya swears there's nothing to find here. Everything is in the portland." / "Not everything that glitters is gold. Foil glitters too!"
- Ideas: portland -> portfolio? Kabya = person. Foil = tinfoil? / "Foil" software?
## Progress
- Platform API: no files attached; solves now 1. Max attempts limited on OSINT chals, so don't guess.
- KEY: Kabya = challenge author. GitHub mithunvoe = "Kabya Mithun Saha" (kabyasaha1812@gmail.com, also claudemakebell@gmail.com in commits).
  Codeforces m_ithunvoe, CodeChef kabyasaha1812, Discord m_ithunvoe (id 604376965906038817, legacy kabya#9255),
  LinkedIn kabya-mithun-saha-b313a2249 (returns 999 to scrapers).
- Portfolio: repo mithunvoe/portfolio_old (renamed from "portfolio" around 2026-10-16, Pages redeployed then).
  Live site https://mithunvoe.github.io/portfolio_old/ is byte-identical to the repo build. Template images have
  only Canva/Yuji Sato XMP. zsteg on them: nothing. No flag in any commit across 27 repos or 5 gists.
- Checked with no result: profile README plus history (output branch = pacman svg), Actions runs/artifacts, issues/releases,
  GitHub avatar, Discord avatar/bio/connections, Discord channels, ductf.com DNS for portland/kabya/etc., the rCTF leaderboard.
- dhaka-pathfinder docs mention "berthing" (ports) and use the word "foil" (coursework, July 2026). Probably a red herring.
- Open: Wayback/archive.ph were down. Retry mithunvoe.github.io/portfolio/ snapshots.
  "portland" might mean portrait, i.e. the profile pic (FB pic URLs in portfolio_old commit d52575e have expired), or LinkedIn/Facebook.
- KEY (user tip from LinkedIn): the real portfolio is https://mithunvoe.xyz/ (Astro, Cloudflare).
  Decoys ("foil"): robots.txt ductf{r0b0ts_n3v3r_h1d3_tr34sur3}; an HTML comment "assembled flag" ductf{x_m4rks_th3_sp0t_0n_th3_m4p};
  robots.txt also has a note aimed at AI crawlers (ignored as an instruction); /photocards/fake.jpg EXIF ductf{f4k3_c4rd_f4k3_fl4g}.
  REAL TRAIL: /photocards/real.jpg EXIF ImageDescription = "Scrap 5 of 5: m4p}". Next: find scraps 1-4.
## Scrap trail on mithunvoe.xyz (real pieces; each sits next to a decoy)
1. index.html HTML comment: "Scrap 1 of 5: ductf{x_m4rks_" (next to a decoy "assembled flag" comment)
2. /lost-and-found/ (from the robots.txt Disallow), item No.04: "Scrap 2 of 5: th3_sp0t_" (decoys: golden flag ductf{y0u_f0und_th3_tr34sur3}; a sticky note claiming "th3_spot_")
3. BaseLayout JS console: atob('U2NyYXAgMyBvZiA1OiAwbl90aDNf') = "Scrap 3 of 5: 0n_th3_" (decoy ductf{c0ns0l3_m4st3r})
4. NOT FOUND YET
5. /photocards/real.jpg EXIF ImageDescription: "Scrap 5 of 5: m4p}" (fake.jpg = decoy ductf{f4k3_c4rd_f4k3_fl4g})
Other decoys: llms.txt ductf{th3_4tl4s_n3v3r_l13s}, the 404 page ductf{l0st_1n_th3_4tl4s}, robots.txt ductf{r0b0ts_n3v3r_h1d3_tr34sur3}
Checked for scrap 4 with nothing found: all sitemap pages, response headers, embedded JSON/hidden text/CSS content, all JS bundles, CV PDF (text, links, metadata, attachments),
 og/favicon/icons/portrait/astro image variants (EXIF, strings), the QR code (a genuine rtvonline link), steghide with simple passwords, DNS TXT/crt, UA cloaking, ~35 guessed paths.
Source repo github.com/mithunvoe/portfolio is private.
- KEY: Scrap 4 is printed visibly on /photocards/fake.jpg, under the blurred photo: "Scrap 4 of 5: 4tl4s_". Its EXIF holds the decoy flag.
## CANDIDATE FLAG: ductf{x_m4rks_th3_sp0t_0n_th3_4tl4s_m4p}  (not submitted; waiting for user confirmation)
