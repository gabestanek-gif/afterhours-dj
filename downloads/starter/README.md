# Starter songs

The After Hours app's **Try it with starter songs** button reads `starter.json` in this folder and downloads every song it lists. Changes here reach the app within a few minutes, with no app update.

Only put songs here that you have the rights to give away: everyone who taps the button gets them.

## Add a song
1. In this folder, click **Add file → Upload files**, drag in the song (MP3 or M4A), and click **Commit changes**.
   Use a simple file name with no spaces, like `my-new-song.mp3`.
2. Open `starter.json`, click the pencil icon, and add a line for it inside `"songs": [ ... ]`:
   `{"file": "my-new-song.mp3", "name": "Artist - Song Title.mp3"}`
   - `file` is the file name you uploaded.
   - `name` is how it's named in the app ("Artist - Title").
   - Put a comma between entries, and none after the last one.
3. Click **Commit changes**.

## Remove a song
Delete its line from `starter.json` (and the comma before it if it was last), commit, then delete the song file itself.

Keep it to around 5–10 songs so the download stays quick on a phone.
