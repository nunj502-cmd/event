ELEXORA QUIZ ARENA — UPDATED ORIGINAL-INTERFACE BUILD
Event date: 23-12-2026

INTERFACE
This update preserves the original ELEXORA_READY_BEFORE_6AM interface and flow. The only landing-page visual addition is the supplied ELEXORA event logo, centered above the existing title. Existing registration, host PIN, team controls, rounds, score controls and question screens are retained.

RUN LOCALLY
1. Extract this ZIP.
2. Open a terminal/Command Prompt in the ELEXORA_READY folder.
3. Run: python -m http.server 8000
4. Open http://localhost:8000 in Chrome.
   Windows users may also double-click START_ELEXORA.bat.

HOST
- Select HOST ACCESS.
- Initial host PIN: 2468. Change it in Host Settings before the event.
- Initial common joining code: ELEXORA26. Change it in Host Settings.
- Host can open/close registration, add/delete teams, control rounds/questions/timer, and manually add or deduct scores.
- Round 2 and Round 3 are offline activities and are manually scored.
- Final results are ranked by total score, highest first, and revealed 3rd, then 2nd, then 1st.
- The supplied winner music starts when VIEW RESULTS is clicked. Browser autoplay restrictions may require a user tap; keep device audio enabled.

SCORING
- Correct answer: +10 points.
- Wrong answer in Rounds 1–4: 0 points.
- Wrong answer in Round 5: -10 points.
- Manual score adjustments are available to the host.

IMPORTANT HOSTING / DATA LIMITATION
This is a single-browser build using browser localStorage. It does not synchronize teams, submissions or scores between separate phones, computers or browsers. Uploading it to Netlify makes the files public but does not create shared live scoring. Supabase is not connected in this package. For multi-device live use, the application needs a secure Supabase integration, database schema, authentication/authorization and Row Level Security policies. Do not treat the local host PIN as production security.

FILES
- questions.json: extracted question bank and answer keys used by the local quiz.
- assets/round1-original.pptx, round4-original.pptx, round5-original.pptx: supplied source decks.
- assets/round2.webp and assets/round3.webp: supplied round activity graphics.
- assets/elexora-logo.webp: supplied event logo.
- assets/winner-music.m4a: supplied winner music.
