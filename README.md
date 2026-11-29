# Renovo

## How updates get published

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
