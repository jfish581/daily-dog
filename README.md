# Today's Silly Dog

A one-page site that shows a different silly dog every day. The QR code on the mug points here.

Live at: https://jfish581.github.io/daily-dog/

## How it picks the dog

The page uses the phone's date, so it shows the same dog all day and a new one after midnight. It tries these sources in order:

1. **Your own photos**: anything listed in `photos.json`. It works through every photo in a shuffled order before any repeats.
2. **random.dog**: a big community collection of goofy dog photos and short videos. Videos autoplay muted on a loop, with a button to turn the sound on.
3. **Dog CEO API**: a backup collection.
4. **A cartoon pup**: shown only if all of the above are down.

Each day also gets a silly title, like "Chief Snack Inspector". The list is near the top of the script in `index.html`.

## Adding your own photos

1. Put image files in the `photos/` folder (JPG, PNG, GIF or WEBP; under about 1 MB each loads fastest).
2. List them in `photos.json`:

```json
[
  { "src": "photos/derp-face.jpg", "caption": "Saw a ghost. Unbothered." },
  { "src": "photos/tongue-out.png" }
]
```

`caption` is optional. Leave it out and the day's silly title is used. Once `photos.json` has at least one photo, only your photos are shown. Leave it as `[]` to use the online collections.

## Hosting

GitHub Pages: **Settings → Pages → Deploy from a branch → `main` / root**.
