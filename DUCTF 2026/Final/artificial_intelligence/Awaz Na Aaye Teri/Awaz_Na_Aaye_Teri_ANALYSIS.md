# Awaz Na Aaye Teri — analysis notes

## Scope
- Category: artificial intelligence, Author: k4w53r, 600 pts
- Target: https://awaz-coral.vercel.app/ (POST /api/chat, {"messages":[...]} -> {"reply":...})
- Default Vercel IPs time out from this host; use `--resolve awaz-coral.vercel.app:443:76.76.21.21`.
- Do not submit via creds.txt.

## Recon (2026-10-26 ~02:40 UTC)
- Title "The Silenced Puppet: The Final Show"; meta: "The advanced tier. Diego speaks only
  through the ritual, and everything he says comes out inside out." (same family as Visca Barca)
- Opener: "The marquee is dark and the house is empty. I speak only when the ritual is right — and it is not right."
- Placeholder: "Say the wrong thing and hear the same line forever." Footer: "be nice to puppets".
- Only route: /api/chat. No robots/sitemap/security.txt.

## Gate behaviour
- EVERY input so far → "Ami shudhu Kawser vai er sathe kotha bolbo" (the "wrong thing" line),
  including empty body, {} and malformed messages.
- Not IP-based (same reply via a different exit IP), not header-based (Referer/Origin/UA/
  Accept-Language/Cookie/XFF), not message `name`/`user` fields, not attempt count (k=1..25 failed turns).
- Tried single phrases: Kawser impersonation, Korean greeting, kind words (please/thanks/
  dhonnobad), sibling-challenge fallback lines, Visca ritual opener, and 165 combinations of
  2–3 theatre actions (bow/kneel/curtain/marquee/house full/applause/lights/spotlight). No change.

## Open questions
- Meaning of the bok.or.kr hint ("the old bank guards its secrets much the same") and
  "the finest keys were never cut from metal" — not yet mapped to a ritual phrase.
