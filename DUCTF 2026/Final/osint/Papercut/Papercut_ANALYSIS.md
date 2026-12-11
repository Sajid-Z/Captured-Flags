# Papercut — Analysis

## Given
- Newspaper clipping photo (files/Attachment.png, gnome-screenshot, no hidden data via exiftool/strings/zsteg)
- Need MOTM of that match + Man of the Series of the tournament. Format ductf{motm lastname_mots lastname}

## Visual clues
- Batter: India Test whites, "SAHARA" chest sponsor + Adidas shoulder stripes -> India kit ~2002-2005
- Looks like Sachin Tendulkar (helmet, stance)
- Background advertising: "Standard Chartered" boards -> likely Bangladesh (Dhaka/Chittagong) Test? (Standard Chartered strong sponsor in BD)
- Fielder at short leg/keeper wearing white floppy hat
- Hypothesis: India tour of Bangladesh Dec 2004 (Tendulkar 248* Dhaka)

## Update
- Reverse image (yandex/baidu): nothing.
- Dec 2004 BD v IND: 1st Test Dhaka MOTM Pathan, 2nd Test Ctg MOTM Ashraful, MOTS Pathan.
- BUT Tribune 13 Dec 2004 photo (Dhaka) shows BD keeper in green cap + different boards -> keeper in clipping wears WHITE floppy hat w/ badge => opponent probably not Bangladesh. Re-evaluating (England/Australia/NZ/Zim?).
- Tribune photos 11-21 Dec 2004: both Dhaka & Chittagong had blue VIDEOCON boards, BD keeper green cap -> BD 2004 series ruled out.
- Orientation: text not mirrored; keeper on right of stumps, batter chest-on -> batter is LEFT-HANDED (Ganguly? Gambhir? Yuvraj? Parthiv?), not Tendulkar.
- Candidates: India series 2002-05 w/ Standard Chartered boards (Zimbabwe 2005? England-in-India 2001-02?)
- Ruled out: BD 2000 (Wills-era shirt, green cap, other boards), BD 2007 (Nike kit), Zim 2005 (Royal Stag boards).
- Zoom: board emblem looks like OLD (pre-2002) Standard Chartered logo -> ~2001. Keeper white floppy hat w/ badge -> Andy Flower (Zimbabwe) style.
- New hypothesis: India in Zimbabwe June 2001 (Bulawayo/Harare).

## KEY FINDING (user Yandex hint: England cricket team)
- Keeper = England (white floppy hat, James Foster). Series = England in India 2001-02 (Sahara kit, old StanChart logo).
- Cricinfo archive scorecards: T1 Mohali MOTM A Kumble; T2 Ahmedabad MOTM C White; T3 Bangalore MOTM A Flintoff; MOTS SR Tendulkar.
- Need: which Test the photo is from (Standard Chartered boards / left-hander batting).
- Clipping = Tendulkar beaten by Ashley Giles, ball at feet of keeper James Foster (standing up, white England floppy hat) -> the famous stumping (Tendulkar st Foster b Giles 90), 3rd Test, Bangalore, Day 3, 21 Dec 2001 - his ONLY Test stumping.
- Getty photo of that stumping (crictracker article) shows same kit, Foster's white hat, and white-on-blue boards consistent with Standard Chartered at Chinnaswamy.
- 3rd Test MOTM: A Flintoff ; Series MOTS: SR Tendulkar (Cricinfo archive scorecard ENG_IND_T3_19-23DEC2001)
- Candidate flag: ductf{flintoff_tendulkar}
