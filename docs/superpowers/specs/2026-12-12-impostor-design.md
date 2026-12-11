# Who is the Impostor? — design (one-phone mode)

**Why:** add a party word game to Game Hub that a group can play by passing one phone around. Online mode, where each player uses their own phone, comes later as a separate design because it needs a realtime backend.

**Approach:** a new hash-routed section (`#impostor`) inside `index.html`, matching the 24 Game. This keeps the hub a single file that also works offline. A separate `impostor.html` was considered and rejected because it breaks the "download index.html" offline copy.

## Rules
- 3–12 players with saved names. 1 impostor, or 2 when there are 7 or more players.
- Crew cards show the secret word and its category. The impostor card says only "You are the IMPOSTOR".
- Words in English and Indonesian, with a remembered toggle. Categories can be chosen. Words don't repeat until a category's pool runs out.
- Flow: deal (pass and peek) → clues (random first player, optional 30/60s timer) → secret vote passed around (no voting for yourself) → result.
- Tie: the tied players get one re-vote. If it's still tied, the impostors survive.
- A caught impostor gets one guess at the word, either typed (case- and accent-insensitive match) or judged by the host.
- Scoring: caught and wrong guess → each crew member +1. Caught and right guess → that impostor +2. Not caught → each impostor +2. With 2 impostors, catching either one is a crew win.
- Scores carry across rounds until reset.

## Builder's calls
- localStorage keys `impNames`, `impLang`, `impUsed`, `impScores`, `impCount`, `impCats`, `impTimer`.
- Reuse the hub's CSS variables and components. All the JS lives in its own IIFE.
