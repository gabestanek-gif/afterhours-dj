# Song packs

The After Hours app shows a **Song packs** section on the Import tab, with one button per pack listed in `packs.json` (for example "EDM", "2010s Hits"). One tap downloads that pack's songs into the app. Changes here reach the app within a few minutes, with no app update. A pack with no songs isn't shown.

Only put songs here that you have the rights to give away (songs you made, or music licensed for sharing). Everyone who taps a pack gets those files.

## Add a pack
1. Make a folder for it here, e.g. `edm`, and upload its songs into it (**Add file → Upload files**, then **Commit changes**). Use simple file names with no spaces, like `my-song.mp3`.
2. Open `packs.json`, click the pencil icon, and add a pack inside `"packs": [ ... ]`:

```json
{
  "name": "EDM",
  "songs": [
    {"file": "edm/my-song.mp3", "name": "Artist - Song Title.mp3"},
    {"file": "edm/another-song.mp3", "name": "Artist - Another Song.mp3"}
  ]
}
```

- `name` is the button label in the app.
- `file` is where the song is, starting from this folder.
- `name` on a song is how it's named in the app ("Artist - Title").
- Packs are separated by commas; no comma after the last one. Same for songs.

3. Click **Commit changes**. Packs show in the order they're listed.

## Remove a pack
Delete its `{ ... }` block from `packs.json` (and the comma that went with it), commit, then delete its folder.
