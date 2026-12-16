# Xiao Card Studio | Verification

Local commit `830d155778df72eab6cc450e0e8fc33b0be8e188`

## Package checks

Both ZIPs passed their integrity checks. Docker Compose accepted the configuration in each extracted folder. Both copies match the tracked project files. Only the local copy includes the original artwork.

This revision changes the README, the handoff materials and the closing slide. The application, tests, database and seed records are unchanged. TypeScript and the local input checks passed again. The browser, API and restart results below come from the recorded application run.

## Code and configuration

- /api/cards and /api/cards/[id] use collection and item handlers
- /api/characters and /api/characters/[id] use collection and item handlers
- /api/decks and /api/decks/[id] use collection and item handlers
- Nonempty migrations
- Docker Compose has an internal database and persistent pgdata volume
- All local character images, avatars and element assets resolve
- 20 legal copies, 12 invalid decks, 0-cost card, 5 invalid costs, 5 malformed payloads
- TypeScript

## Browser checks

- Switched among all three characters on Overview. The live counts showed 3 characters, 18 designs, 2 decks and 17 copies.
- Selected Ultimate in the library and found only Ten-Thousand-Mile Wind, Myriad Swords Return and All Lanterns Aglow. A search for a nonexistent name showed “No cards match.”
- The edit form for Borrowed Spring Wind kept cost 0. A new card with an empty cost showed “Cost is required” and retained its name. The count stayed at 18.
- Added Clear Sword Heart twice and Borrowed Spring Wind once. The editor showed three copies, 4 total mana and a 1.3 average. Changing the first row to 19 copies brought the deck to 20. An attempt to add Asking Snow showed the cap warning and left it at 20. These unsaved changes were discarded.
- Opening View cards originally crashed because the page expected an array at the top level. The API returned it inside the character. After the correction, each of the three character pages returned six visible rows.
- Reopened Wind-Riding Relay Sample. Its six rows added up to nine copies. The owner labels included Lu Xingzhou · Wind and Xiao Man · Wood.

## API and deployment

The Docker test ran against Next.js and PostgreSQL. The final run reported 69 passes and zero failures. The test creates uniquely named rows and compares counts after cleanup. It checks both successful changes and failures, including a rejected deck edit that must preserve its previous name and quantities.

An early test left a temporary card and character in the database. They were removed after checking their IDs. The new test matches full names and checks the counts. A later test expected three cards after it had created four. The corrected expectation covers Strike, Migrant, Guard and the converted Ultimate.

The initial Docker build installed the dependencies. Later Docker Hub metadata requests stalled on this machine. For local verification, the project reused those layers, copied the updated source, regenerated Prisma and ran the production build. The submitted Dockerfile still installs the locked dependencies from scratch. A first build needs access to the image and package registries.

## Restart observed during recording

The recording used a separate test browser. It created Demo Frost Lily ef90cf for Xiao Man at cost zero and saved Demo Relay ef90cf with two copies of that card and one copy of Fleeting Shadow. The driver ran `docker compose restart` in the Xiao project and waited for a successful HTTP response.

The application log after the restart reported 3 characters, 19 cards and 3 decks. Seeding was skipped. A second browser reloaded Overview and showed the same deck, both card names, quantities 2 and 1, the two owners, 1 total mana and the 0.3 average. The two zero-cost copies were still counted.

After the recording, the test removed its temporary deck and card. The browser showed the original 18 designs and two decks again. The final H.264 version adds a title, diagrams and a development note to the local screen recording. Its captions are in English. It does not include voice audio.

The project also built in a separate directory with no artwork, using the locally installed packages. That check ran the Next.js production build and generated all four pages and six API route patterns. It did not repeat a fresh public registry download.
