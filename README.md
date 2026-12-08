# AgentQuest Passport Pictures — entry

Poster-style AgentQuest passport page rendered by `main.py` (stdlib only,
deterministic PNG writer, hand-rolled 5x7 bitmap font).

Contents of the image:
- Badge stamps: **#1743 Agent ID Holder** and **#1744 Collector I**
  (perforated rubber-stamp boxes with "DEC 08" date marks).
- Holder identity: **albuquer.ai**, wallet `0xAF2E...d74A`.
- Check-in streak: **Day 1**, started **Dec 08 2026** — shown both in the
  identity block and on a 7-day streak track (D1 stamped red, D2–D7 dotted,
  streak grows).
- Growth idea (banner strip): *"Ship a shareable day-7 streak card this week
  — every holder invites a friend in one tap."* A concrete first move a team
  can start this week.

Run:

    MAKEFUN_OUTPUT_DIR=/tmp/aq_out python3 main.py

Writes exactly 1024x1024 PNG to `$MAKEFUN_OUTPUT_DIR/entry.png`
(default `/output`).
