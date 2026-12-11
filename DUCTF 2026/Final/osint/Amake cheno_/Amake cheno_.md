===============================================================================
DUCTF 2026 Final - Amake cheno? Writeup
Category: OSINT
Points: 500
Author: mithunvoe
===============================================================================

CHALLENGE DESCRIPTION:
----------------------
Kabya swears there's nothing to find here. Everything is in the portland.

Not everything that glitters is gold. Foil glitters too!

Flag format: `ductf{...}`

FILES PROVIDED:
--------------
- None

SOLUTION:
---------

1. IDENTIFY KABYA

   The challenge author is "mithunvoe". The GitHub profile of that user
   shows the name "Kabya Mithun Saha", so Kabya is the author himself.
   "Amake cheno?" is Bangla for "Do you know me?".

   Other accounts found for the same person:
   - Codeforces: m_ithunvoe
   - CodeChef: kabyasaha1812
   - Discord: m_ithunvoe (formerly kabya#9255)

2. RULE OUT GITHUB ("NOTHING TO FIND HERE")

   The GitHub account has a repo called portfolio_old. It was renamed
   from "portfolio" a few days before the event. Its GitHub Pages site is
   identical to the repo and holds nothing useful. The same goes for
   every public repo, the commit history, the gists, the profile README
   and Discord. "Portland" means the portfolio, but the current one, not
   this old one.

3. FIND THE REAL PORTFOLIO

   The LinkedIn profile, and later the GitHub website field, link to
   the current portfolio:

     https://mithunvoe.xyz/   ("The Systems Atlas", built with Astro)

4. UNDERSTAND THE HINT

   "Not everything that glitters is gold. Foil glitters too!" warns that
   the site is full of fake flags. Some of them are aimed at AI
   assistants. The real flag is split into five pieces labelled
   "Scrap N of 5".

   Decoy flags found (all fake):
   - robots.txt               ductf{r0b0ts_n3v3r_h1d3_tr34sur3}
   - homepage HTML comment    ductf{x_m4rks_th3_sp0t_0n_th3_m4p}  (scrap 4 missing)
   - /lost-and-found/ item 03 ductf{y0u_f0und_th3_tr34sur3}  ("shiny golden flag")
   - /lost-and-found/ item 06 sticky note claiming scrap 2 is "th3_spot_"
   - /llms.txt                ductf{th3_4tl4s_n3v3r_l13s}
   - JS console               ductf{c0ns0l3_m4st3r}
   - fake.jpg EXIF            ductf{f4k3_c4rd_f4k3_fl4g}
   - 404 page HTML comment    ductf{l0st_1n_th3_4tl4s}

5. COLLECT THE SCRAPS

   Scrap 1 - homepage source, HTML comment:
     <!-- Scrap 1 of 5: ductf{x_m4rks_ -->

   Scrap 2 - robots.txt disallows /lost-and-found/. Item No. 04 on that
   page is "a torn scrap of an old map":
     Scrap 2 of 5: th3_sp0t_

   Scrap 3 - the site-wide JS bundle prints a base64 string to the
   console:
     atob("U2NyYXAgMyBvZiA1OiAwbl90aDNf")  ->  Scrap 3 of 5: 0n_th3_

   Scrap 4 - the photocard-forgery project page links to full-size
   example cards. The fake card (/photocards/fake.jpg) has a decoy flag
   in its EXIF, but the real scrap is printed on the image itself,
   under the blurred photo:
     Scrap 4 of 5: 4tl4s_

   Scrap 5 - EXIF ImageDescription of the real card
   (/photocards/real.jpg):
     exiftool real.jpg  ->  Scrap 5 of 5: m4p}

6. ASSEMBLE

     ductf{x_m4rks_ + th3_sp0t_ + 0n_th3_ + 4tl4s_ + m4p}
     -> ductf{x_m4rks_th3_sp0t_0n_th3_4tl4s_m4p}

   ("X marks the spot on the atlas map", which fits the site's name,
   "The Systems Atlas".)

TOOLS USED:
-----------
- GitHub API / git clone (profile, repos, history, gists)
- Discord API (author profile and messages)
- LinkedIn (portfolio link)
- curl (site mirroring, robots.txt, sitemap, assets)
- exiftool (image metadata)
- base64
- Visual inspection of the photocard images

FLAG: ductf{x_m4rks_th3_sp0t_0n_th3_4tl4s_m4p}
