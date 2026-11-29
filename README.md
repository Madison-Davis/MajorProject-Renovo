# Renovo

For saving Voyage places from the deployed GitHub Pages site, follow
[voyage/SETUP.md](voyage/SETUP.md) to connect a Free Supabase database.
Cloud configuration enables private sign-in and saving across devices.
The local workflow below remains available when cloud settings are empty.

Run the dashboard locally for the local-file Voyage workflow:

```sh
python3 server.py
```

Open http://127.0.0.1:8000. Requires Python 3.9 or later; no dependencies.
The server binds only to your Mac's loopback address.
The default Obsidian vault is the sibling Git checkout at `../codex`; pass
`--vault "/path/to/vault"` to use another vault directory.
Workout entries remain in browser local storage.

## How updates get published

Update content in the iCloud Obsidian codex vault. Compaulo picks up notes with
the `compaulo-codex: true` property.

Obsidian's iCloud path,
`~/Library/Mobile Documents/iCloud~md~obsidian/Documents/codex`, is the Git
checkout for `Madison-Davis/MajorProject-Codex`. Commit and push from that
checkout to `main`.

This triggers the Compaulo build and deployment.

In Renew → Fitness Studio → Insights, import a FitNotes `.fnw` backup to view
completed-set distribution by muscle group, average sets per week, exercise
load trends, weekly sets by muscle group, and weekly workout frequency. Importing
another backup adds new workouts and refreshes matching workout IDs. Imported
workout data is stored in this browser only; use **Clear imported data** to
remove it. Exercises assigned to multiple muscle groups count in each group;
group percentages are normalized across those group assignments. Exercises
without completed sets are omitted. Exercise progression can be shown for one
exercise, all exercises, or grouped by muscle.

In local file mode, Voyage places save to `voyage/public/data.json` in its `places` array through
`server.py`. Existing browser places migrate automatically on first successful
connection. Starter examples are not saved. Saving requires the local server;
failed saves leave the form open for retry. Existing file metadata is preserved.
