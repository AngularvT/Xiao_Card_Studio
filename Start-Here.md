# Xiao Card Studio | Local handoff

## Run the app

1. Start Docker Desktop or OrbStack.
2. Extract `Xiao-Local-With-Art-Revised.zip` for a local preview with artwork. Open a terminal in the folder containing the Dockerfile.
3. Run the commands below. Open [Xiao Card Studio](http://127.0.0.1:3218/) when the log shows `Ready`.

```sh
docker compose up -d --build
docker compose logs --tail 30 app
```

## Prepare the public repository

Extract `Xiao-GitHub-Source-Revised.zip`. Put its project files in the repository root, including `.env.example` and the whole `docs` folder. The README links to both diagrams and `docs/Viber-Excerpts.md`, which contains 25 of the 29 Viber prompts and selected test results. This copy uses placeholders for the local artwork. The README covers both workflows and the restart check.

These archives contain file snapshots. The original Git history stays in the local project. The local commit is `830d155778df72eab6cc450e0e8fc33b0be8e188`. If you create a new commit when publishing, use the full SHA from the commit you actually pushed.

## Review the supporting files

- `Xiao-Demo-Revised.mp4` is a local browser test with English captions and no voice track. It shows the optional artwork.
- `Viber-Excerpts.md` contains selected development exchanges and test results.
- `Xiao-Architecture.png` and `Xiao-ERD.png` show the system and the database.
- `Xiao-Demo-Script.docx` follows the 1 minute 41 second video, with eight timing cues for the Frost Lily example.
- `Walkthrough.md` gives a separate example for a live demonstration using Morning Mist.
- `Verification.md` records the checks and the scope of this revision.

## Course portal

Use assignment ID `final` and rubric version `1.0.0`. Enter the public repository URL and the full commit SHA. Attach the recording and required supporting files. Check the course instructions for any separate disclosure or evidence requirements.
