===============================================================================
DUCTF 2026 Final - Papercut Writeup
Category: OSINT
Points: 500
Author: @sh
===============================================================================

CHALLENGE DESCRIPTION:
----------------------
As a big cricket fan, I sometimes collect newspaper clippings about my
favourite players. Recently, I came across a newspaper clipping about a match
between two teams. Can you find out who won the Man of the Match award for
that match and the Man of the Series award for the tournament?

flag format: `ductf{motm lastname_mots lastname}`

FILES PROVIDED:
--------------
- Attachment.png

SOLUTION:
---------

1. INITIAL RECONNAISSANCE

   exiftool / strings / zsteg: the only metadata was "gnome-screenshot".
   Nothing was hidden, so this is pure image OSINT.

2. READ THE CLIPPING

   The black-and-white newspaper photo shows:
   - Batter in India Test whites with "SAHARA" on the chest
     (Sahara sponsored India from 2001 to 2013)
   - Wicketkeeper standing up to the stumps in a white floppy sun hat with
     a badge
   - "Standard Chartered" boundary boards. On zooming in, the emblem between
     the two words is the bank's OLD (pre-2002) logo, which points to
     ~2001.
   - The batter has swung across the line and missed. The ball is at the
     keeper's pads.

3. DEAD ENDS

   Standard Chartered is a big sponsor in Bangladesh, so I first checked
   India's Tests there and in Zimbabwe, comparing photos from The Tribune
   and the old Cricinfo archive:
   - BD 2000 (Dhaka): India wore a different shirt logo, not Sahara. The BD
     keeper wore a green cap, and the boards were different.
   - BD 2004 (Dhaka/Chittagong): Videocon boards and a green cap.
   - BD 2007: Nike kit with blue piping.
   - Zimbabwe 2001: the series was sponsored by Zimbabwe Sun.
   - Zimbabwe 2005: Royal Stag boards.
   None of them matched.

4. IDENTIFY THE FIELDING SIDE

   Reverse image search (Yandex) on the clipping returned "England cricket
   team". England's white sun hat fits the keeper. An England tour of India
   with India in Sahara kit and the old Standard Chartered logo means
   England in India, 2001-02. The keeper is debutant James Foster.

5. IDENTIFY THE MOMENT

   A keeper standing up, the batter beaten while swinging at a spinner, and
   the ball at the keeper's feet match a famous moment from that series:

     Tendulkar st Foster b Giles 90
     3rd Test, M. Chinnaswamy Stadium, Bangalore, Day 3 (21 Dec 2001)

   It was the only stumping of Tendulkar's 200-Test career. A Getty photo
   of that dismissal (used by Crictracker) shows the same kit, Foster's
   white floppy hat, and white-on-blue boards consistent with Standard
   Chartered.

6. GET THE AWARDS

   Old Cricinfo archive scorecards
   (i.imgci.com/link_to_database/ARCHIVE/2001-02/ENG_IN_IND/SCORECARDS/):

     T1 Mohali      - Man of the Match: A Kumble
     T2 Ahmedabad   - Man of the Match: C White
     T3 Bangalore   - Man of the Match: A Flintoff
                      Man of the Series: SR Tendulkar

   Bangalore Test -> MOTM Flintoff, series MOTS Tendulkar.

TOOLS USED:
-----------
- exiftool / strings / zsteg (ruling out embedded data)
- ImageMagick (cropping and upscaling the boards, hat and shirt)
- Yandex reverse image search (geo-sleuth revimg.py)
- The Tribune online archive and old Cricinfo archive (photos, scorecards)

FLAG: ductf{flintoff_tendulkar}
