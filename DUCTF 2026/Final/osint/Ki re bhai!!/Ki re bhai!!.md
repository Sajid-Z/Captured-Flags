===============================================================================
DUCTF 2026 - Ki re bhai!! Writeup
Category: OSINT
Points: 0
Author: Tauseef
===============================================================================

CHALLENGE DESCRIPTION:
----------------------
Something is hidden where most people would never think to look. Your job is
to explore the available information, recent trends, posts, event page, and
blogs. Examine the images carefully and spot the detail that others might miss.

Take your time, follow the clues, and trust your attention to detail. The flag
is waiting to be found. There is a hint given in the challenge name! Let's see
if you can find it.

Hint 1: Follow the DUCTF 2026 Facebook event page!! The flag is somewhere out
        there.
Hint 2: The last Facebook post from this event page contains something you may
        be searching for.

FILES PROVIDED:
--------------
- None

SOLUTION:
---------

1. INITIAL RECONNAISSANCE

   Checked the obvious places first: the ductf.com CTF platform (config, OG
   banner, favicon), the Discord server channels and the CSEDU Informatics
   Club Facebook page (facebook.com/cseduic). None of them held the flag, but
   a #memes message ("Bhai I clicked GOING, now give flag?") pointed at the
   Facebook EVENT page. The hints confirmed this.

2. FIND THE EVENT PAGE AND THE LAST POST

   Event: https://web.facebook.com/events/1042252312177519/?active_tab=discussion

   Logged out, Facebook only serves 200x200 thumbnails, so the page was
   opened in headless Chrome over the DevTools protocol with session cookies
   (c_user, xs, datr, sb). Note: www.facebook.com redirects, so use
   web.facebook.com.

   The last post in the discussion tab is:
     "#appreciation A Big Shoutout to Our DUCTF 2026 Problem Setters!"
   It lists 11 setters. The first four names end in "Bhai" (Abdullah Ibne
   Masud Bhai, Bholanath Das Niloy Bhai, Muztoba Sinha Bhai, Yeamin Kaiser
   Bhai), which is the "Ki re bhai!!" hint in the challenge name. The post has
   11 photos (album pcb.1066421459760604).

3. CHECK THE CAPTION

   Expanded "See more" and checked the full caption text for zero-width
   characters, homoglyphs and hidden mentions. Nothing hidden; it is just
   the setter list and hashtags.

4. DOWNLOAD ALL 11 PHOTOS AT FULL RESOLUTION

   Walked the photo viewer with ArrowRight in headless Chrome and saved every
   scontent CDN response via Network.getResponseBody. EXIF is stripped by
   Facebook, so the hidden detail has to be visual.

5. SPOT THE DETAIL

   Photo 4 (1365x2048, man in a light-blue puffer jacket in a snowy forest)
   has small black text written diagonally (about 52 degrees) through the
   dark tree branches at the top right (around x=640-960, y=20-320). At normal
   viewing size it blends into the branches.

6. EXTRACT THE TEXT

   Cropped, enlarged and rotated the text so it reads horizontally:

     convert 04.jpg -crop 340x320+630+0 +repage -filter Lanczos \
             -resize 400% -background white -rotate 52 +repage out.png

   The text reads DUCTF{L00k_c4r3Fu11y} ("Look carefully"), which matches
   the challenge description: "spot the detail that others might miss".

7. VERIFY

   The "oo" are zeros and the "c" is lowercase. The organisers accepted the
   flag.

TOOLS USED:
-----------
- Headless Google Chrome + Chrome DevTools Protocol (Python websockets)
- Facebook session cookies for full-resolution images
- ImageMagick (crop / resize / rotate)
- exiftool (metadata check)

FLAG: DUCTF{L00k_c4r3Fu11y}
