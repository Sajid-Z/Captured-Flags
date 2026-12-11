===============================================================================
DUCTF 2026 Final - M4g1c Writeup
Category: OSINT
Points: 500
Author: @sh
===============================================================================

CHALLENGE DESCRIPTION:
----------------------
Magic items have wonderful powers ranging from helping you with upgrades to
boosing various things in your Village and army. Can you find the flag hidden
in the village?

FILES PROVIDED:
--------------
- Attachment.jpeg

SOLUTION:
---------

1. INITIAL RECONNAISSANCE

   Checked the image with exiftool, strings and binwalk.
   There was no useful metadata and no appended data, so the flag had to be
   found from what the image shows.

2. IDENTIFY THE GAME AND PLAYER

   The screenshot shows the Clash of Clans "Magic Items" window (the
   challenge description quotes this window's text). The top-left corner
   shows:
   - Player name: Nafim™♥Rush
   - XP level: 176
   - Clan name: Stahlritter

   "Hidden in the village" points to in-game player or clan data.

3. FIND THE CLAN

   ClashOfStats has a public API that needs no key. Searching it for the
   clan name returned one match:

     curl "https://api.clashofstats.com/search/clans?q=Stahlritter"
     -> #2GYRLV992  Stahlritter  (BD-based, level 15, 46 members)

4. CONFIRM THE PLAYER

   The clan's member list includes the player from the screenshot:

     curl "https://api.clashofstats.com/clans/2GYRLV992/members"
     -> #Q9PLCYCJV  Nafim™♥Rush  (level 176)

   The name and XP level both match the screenshot.

5. READ THE CLAN DESCRIPTION

     curl "https://api.clashofstats.com/clans/2GYRLV992"

   The description ends with a base64 string:

     "✅ international clan, based in BD🇧🇩 ✅ Consistent clan wars
      ✅Looking for permanent active members.
      ZHVjdGZ7MF9tWV9nMGRfdV9mMW40MTFZX2YwVW5kX20zX2MwbmcwfQ"

6. DECODE

     echo 'ZHVjdGZ7MF9tWV9nMGRfdV9mMW40MTFZX2YwVW5kX20zX2MwbmcwfQ==' | base64 -d
     -> ductf{0_mY_g0d_u_f1n411Y_f0Und_m3_c0ng0}

TOOLS USED:
-----------
- exiftool / strings / binwalk (ruling out embedded data)
- ClashOfStats public API (clan search, clan details, member list)
- base64

FLAG: ductf{0_mY_g0d_u_f1n411Y_f0Und_m3_c0ng0}
