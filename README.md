# Utopize VR books: content

The content of the Utopize Tangible VR Book app (Quest 3). When the app starts, it downloads `books.json` from here, lets the user pick the book in front of them, then downloads that book's `layout.json` and media. To change what's in the headset, change the files here and push; no new APK is needed.

## Editing: editor.html

Open `editor.html` from your local copy of this repository:

- **Open content folder…** (Chrome / Edge): pick this folder. Save writes straight into it. The folder is remembered.
- **Import folder…** (any browser): pick this folder. Read only: Save downloads the changed files, which you then copy in.

Then:

- The **Book** dropdown lists the folders in `books/`. **+ New** makes a new one. Set its title, description and cover (from its media folder) for the headset's book menu.
- Cards and audio can only use files from that book's `media/` folder. In the file chooser, **+ Add files to media…** copies new files in (web-safe names).
- **Save**, then commit and push (e.g. GitHub Desktop). The headset picks it up the next time the app starts.

Online at `https://<user>.github.io/<repository>/editor.html` it shows the published content (read only).

## Structure

```
books.json                  the list of books shown in the app's menu
books/
  utopize/                  one folder per book
    cover.png               picture shown in the book menu (optional)
    layout.json             what each marker of this book shows (made with editor.html)
    media/                  every file layout.json uses
      BookModel.glb
      poster.png
      ...
editor.html                 the editor for all of this
.nojekyll                   keep this (empty) file: it stops GitHub from hiding or changing files
```

## books.json

```json
{
  "version": 1,
  "books": [
    {
      "id": "utopize",
      "title": "Utopize",
      "description": "Utopize tangible VR book",
      "cover": "books/utopize/cover.png",
      "layout": "books/utopize/layout.json"
    }
  ]
}
```

- `id`: short name, letters, digits and `-` only. The app remembers downloaded files per book by this id.
- `title`, `description`: shown in the app's book menu.
- `cover`: optional picture for the menu.
- `layout`: where the book's layout.json is. Its media is in the `media` folder next to it.

## Adding a book

1. Pick an id (letters, digits, `-`).
2. Easiest: in `editor.html`, **+ New**, fill it in and **Save**: it creates the folder, its layout.json and media, and adds it to `books.json`.
3. By hand: write its `layout.json`, copy every file it uses into `books/<id>/media/`, and add the book to `books.json` (copy an entry; put a comma between entries).
4. Push.

## File rules

- File names: no spaces and no accented or non-Latin letters (`street-view.jpg`, not `street view.jpg`). Names must match `layout.json` exactly, including upper/lower case.
- Images: `.png` / `.jpg`, up to about 4096 px wide.
- 360 portals: `.jpg`, 2:1, up to 8192 x 4096. Mark them `"type": "portal"` in layout.json (the editor's 360° checkbox).
- Videos: `.mp4` (H.264), standard (not "fragmented") MP4. Screen recordings and web downloads often are fragmented and won't play on the headset; fix a video first with:
  `C:\ffmpeg\bin\ffmpeg.exe -i "input.mp4" -map 0 -c copy -movflags +faststart "output.mp4"`
- 3D models: `.glb` (single file). Export `.gltf` models as `.glb`.
- Audio: `.mp3` (also `.ogg` / `.wav`).
- Each file under 25 MB when uploading in the browser, under 100 MB with GitHub Desktop / git.

## Publishing (first time)

1. Create a **public** repository on GitHub (e.g. `utopize-content`) and push this folder's contents to it (books.json at the top level).
2. Repository **Settings > Pages**: Source **Deploy from a branch**, branch **main**, folder **/ (root)**, Save.
3. After a minute, `https://<user>.github.io/<repository>/books.json` opens in a browser. That address is what the app is built with.

Changes go live 1 to 10 minutes after a push (GitHub caches files briefly).
