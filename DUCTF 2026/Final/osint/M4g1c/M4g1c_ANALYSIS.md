# M4g1c — Analysis

## Given
- desc: "Magic items ... Can you find the flag hidden in the village?"
- files/Attachment.jpeg: Clash of Clans screenshot (Magic Items window)

## Findings
- No useful EXIF / appended data.
- Player name: `Nafim™♥Rush` (Nafim™❤Rush), XP level 176, clan: `Stahlritter`
- Resources: gold 8,782,701, elixir 7,124,772, DE 150,084, gems 599, builder base trophies? 31 (league icon)
- Next: find player tag / clan "Stahlritter" via clash stats sites; flag likely in clan description / player data.

## KEY FINDING
- clashofstats API: player `Nafim™♥Rush` = #Q9PLCYCJV (lvl 176), in clan `Stahlritter` #2GYRLV992 (BD-based)
  - `curl https://api.clashofstats.com/search/clans?q=Stahlritter`, `/clans/2GYRLV992`, `/clans/2GYRLV992/members`
- Clan description ends with base64: `ZHVjdGZ7MF9tWV9nMGRfdV9mMW40MTFZX2YwVW5kX20zX2MwbmcwfQ`
- Decoded → `ductf{0_mY_g0d_u_f1n411Y_f0Und_m3_c0ng0}` (submit as DUCTF{...} if case-sensitive prefix required)
