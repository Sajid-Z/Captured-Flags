===============================================================================
DUCTF 2026 Final - Tequila Writeup
Category: OSINT
Points: 0
Author: k4w53r
===============================================================================

CHALLENGE DESCRIPTION:
----------------------
Hello, I am Diego.
The biggest truth of my life? I love tequila.
The biggest lie of my life? I love my wife.
I have many things to tell to the world. That's why I created a platform where
I post contemporary videos. In one of my self introductory videos, the author
had left a digital trace. Follow that trace and go for the glory!!!

Flag Format - DUCTF{some_text}

FILES PROVIDED:
--------------
- None

SOLUTION:
---------

1. IDENTIFY DIEGO

   A tequila-loving Diego who can't stand his wife is the puppet from the
   "Awkward Puppets" YouTube channel (UCQG4cX86zZ51IU2cerZgPSA). His "platform"
   is that channel.

2. FIND THE SELF-INTRODUCTORY VIDEO

   Listing the channel's videos with yt-dlp and filtering for "Meet" turned up
   "Meet Diego" (3dgx7EU66fQ).

3. FIND THE AUTHOR'S DIGITAL TRACE

   Dumped all ~1600 comments with yt-dlp (--write-comments) and sorted them
   newest first. The newest comment was from @GrowWithKawser
   (k4w53r = Kawser):
     "Hello, I am Kawser. Did you guys know I have a yt channel???"

4. PIVOT TO KAWSER'S CHANNEL (@GrowWithKawser)

   Pulled the comments on all 6 videos. Kawser left several comments on
   their own videos:
   - Nutrimind-AI video:  DUCTF{aha_ki_anondo_akashe_batashe}            (decoy)
   - Java socket video:   DUCTF{buker_majhe_agun_jole_neve_na_re_jol_chetale} (decoy)
   - Bandarban trekking video (GnR5IRJ0-dw):
       "DUCTF{J4n1_B0dLAyni  Yeah I was so much cringe in the corona days
        (still now). https://youtube.com/shorts/akrGCouU43I"
     -> fragment 1: DUCTF{J4n1_B0dLAyni

5. FOLLOW THE SHORT

   Kawser's comment on the short akrGCouU43I:
     "_Buk3r_Kh4CHay  I also have a deployed live site, maybe you will find
      the next part there, good luck!!!"
   -> fragment 2: _Buk3r_Kh4CHay

6. FIND THE LIVE SITE

   - A frame of the Nutrimind-AI demo video showed github.com/Mayamoho, which
     is Kawser's GitHub account. Its portfolio site is
     portfolio-sable-nu-70.vercel.app, owned by "Abu Kawser".
   - The meta description on the GrowPilot deployment (growpilot-ashy.vercel.app)
     mentions Kawser's personal domain: abukawser.xyz.
   - abukawser.xyz hosts the Shotorko prototype. Its HTML source ends with:
       <!-- shotorko/prototype · build marker · flag fragment 4/4:
            _UD45h_n1LaV_P4kh1} -->
   - The comment exists only on the deployed site. The repo's
     web/index.html does not have it.
   -> final fragment: _UD45h_n1LaV_P4kh1}

7. ASSEMBLE

   DUCTF{J4n1_B0dLAyni + _Buk3r_Kh4CHay + _UD45h_n1LaV_P4kh1}
   The flag is a Banglish phrase: "jani bodlayni buker khachay udash nilav
   pakhi".

TOOLS USED:
-----------
- yt-dlp (channel listing, comment dumping, video/frame download)
- ffmpeg + tesseract (OCR on video frames to spot the GitHub handle)
- GitHub API / git clone (Mayamoho repos and deployments)
- curl / dig (deployed site source, domain recon)

FLAG: DUCTF{J4n1_B0dLAyni_Buk3r_Kh4CHay_UD45h_n1LaV_P4kh1}
