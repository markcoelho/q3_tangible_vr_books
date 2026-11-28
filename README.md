# Utopize VR books: content

The content of the Utopize Tangible VR Book app (Quest 3). When the app starts, it downloads `books.json` from here, lets the user pick the book in front of them, then downloads that book's `layout.json` and media. To change what's in the headset, change the files here and push; no new APK is needed.

## Structure

```
books.json                  the list of books shown in the app's menu
books/
  utopize/                  one folder per book
    cover.png               picture shown in the book menu (optional)
    layout.json             what each marker of this book shows (made with Layout Editor.html)
    media/                  every file layout.json uses
      BookModel.glb
      poster.png
      ...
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

1. Make a folder `books/<id>/` with a `media/` folder inside.
2. Make its `layout.json` with **Layout Editor.html** (Open… an existing one or start fresh, then Save; it goes to Downloads). Put it in `books/<id>/`.
3. Copy every file the layout uses into `books/<id>/media/`.
4. Add the book to `books.json` (copy an entry; put a comma between entries).
5. Push.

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
