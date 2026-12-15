# Snooker & pool club manager · demo

A working demo by Navera Marketing, live at https://zeus-shourya.github.io/club-demo/ (built 2026-12-14 for reel 12 in
`D:\E-BOOK\navera-reels\reels\12-snooker-club`).

- `#t=1..4`: the page a table QR opens (start game, add player, end and split the bill, pay by UPI or cash).
- `#tables`, `#pay`, `#dash`: the owner's live tables, payments to confirm, and today's report.
- Sample club "Cue Corner"; data lives in localStorage on one device only. For a real club, add a sync relay
  (like Elementa's ntfy) so the table QR phones, counter and owner phone share one state.

Local preview: `serve.ps1 -Port 4551 -Root D:\E-BOOK\club-demo` (launch.json entry `club-demo`).
