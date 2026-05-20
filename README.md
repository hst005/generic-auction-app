# Generic Auction App

A single-page, zero-backend auction app for **any** auction night — cricket, fantasy, mock IPL, office games, whatever. Configure captains, budgets and player list at runtime, and run a live auction with cross-device sync via Firebase.

- Host configures the auction at start: **number of captains, max slots per captain, starting points per captain**
- Host pastes the **list of players** to be auctioned (one per line)
- Viewers see live updates on any device (read-only)
- Data persists for **12 hours** in browser storage and syncs via Firebase Realtime Database
- One-click **Excel export** at the end (summary + per-team + all-players + unsold sheets)

---

## How it differs from the original T15 app

This is a generic fork of [hst005/open-ground-t15-auction](https://github.com/hst005/open-ground-t15-auction):

| Feature                            | T15 app             | Generic app          |
|------------------------------------|---------------------|----------------------|
| Captains                           | Hard-coded (6)      | Asked at setup       |
| Starting budget                    | Hard-coded (1000)   | Asked at setup       |
| Max slots per captain              | Not enforced        | Asked & enforced     |
| Player list                        | Hard-coded (~50)    | Pasted at setup      |
| CricHeroes profile links           | Yes                 | Removed              |
| Per-player notes                   | Yes                 | Removed              |
| Firebase project (database)        | `auction-series`    | `auction-series` (same — different `roomId`) |

The Firebase config is identical, so the same database is reused; rooms are isolated by ID.

---

## PINs

| Role   | PIN  | What they get                                                                 |
|--------|------|-------------------------------------------------------------------------------|
| Host   | 8888 | Setup wizard on first run, then full controls (pick, sell, unsold, edit, etc.) |
| Viewer | 1234 | Live read-only view.                                                          |

---

## Host setup flow (first run after reset)

1. Log in with the host PIN (`8888`).
2. **Step 1 — Basics**
   - Number of captains (e.g. `4`, `6`, `8`)
   - Max slots per captain (e.g. `10`)
   - Starting points / budget per captain (e.g. `1000`)
   - Room ID — share with viewers; same ID = same live room
3. **Step 2 — Captain names** — type the name of each captain.
4. **Step 3 — Player list** — paste the players, one per line.
5. Click **Start Auction**.

After that, the regular auction screen appears: pick random / pick manual, sell, unsold, undo, re-auction, export.

---

## Host workflow (during auction)

1. **Pick Random Player** — pulls one from the available pool.
2. **Assign Player** — pick the winning captain, type the price, hit **Sold**. Budget is auto-deducted and the slot is taken.
   - Captains with their slot cap hit are auto-disabled in the dropdown.
3. **Unsold** — if no bids.
4. **Undo Last** — reverses the last sale or unsold mark (refunds budget too).
5. **+ Add Player** — slot in someone missed.
6. **Re-auction Unsold** — at the end of a round, brings unsold players back.
7. **Download Excel** — multi-sheet workbook.
8. **Reset Auction** — wipes everything and re-opens the setup wizard.

---

## Hosting / deployment

It's still a 100% static site, so any static host works:

- Open `index.html` directly — single-device mode.
- Drag the folder into <https://app.netlify.com/drop> for a public URL.
- Push to GitHub Pages / Vercel / Cloudflare Pages — same thing.

Share the URL + viewer PIN with everyone. They will land on the same room as the host (room ID is stored per browser, default `generic-auction`).

---

## Cross-device live sync (Firebase)

The Firebase config is already filled in (same database as the T15 app). Different auctions on the same Firebase project are isolated by `roomId`:

- Default room: `generic-auction`
- Host can change this in **Step 1 — Basics** of the setup wizard.
- Viewers must use the same room ID. The simplest way: open the same deployed URL on the same browser (room ID is cached locally) — or have the host share the room ID and viewers paste it after logging in once (a future enhancement; today it defaults to whatever's stored in the host's browser).

> Tip: To run two simultaneous auctions on different rooms, deploy the same site twice (or use two different browsers) — each instance picks its own room.

---

## Data & persistence

- **Local storage**: state cached under `generic_auction_state_v1`, auto-clears after **12 hours**.
- **Firebase**: state mirrored to `/auctions/<roomId>` in the same Realtime Database.
- After the event, you can delete the Firebase data from the console.

---

## Security note

Firebase rules are still in test mode (read/write to anyone with the URL). For a private friend group auction this is fine. For anything more sensitive, tighten the rules in the Firebase console after the event.
