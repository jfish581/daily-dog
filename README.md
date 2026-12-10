# Today's Silly Dog

A one-page site that shows a different silly dog every day. The QR code on the mug points here.

Live at: https://jfish581.github.io/daily-dog/

## How it picks the dog

The page uses the phone's date, so it shows the same dog all day and a new one after midnight.

- **Your photo days:** starting Christmas Day 2026 (which is always one of yours), on random days 2 to 7 days apart (roughly one day in four or five), it shows one of your photos from the `photos/` folder. Every photo shows once, in a shuffled order, before any repeat, and each pass through uses a new order.
- **Every other day:** a photo or short video from **random.dog**, a big community collection of goofy dogs. Videos autoplay muted on a loop, with a button to turn the sound on.
- **Backups:** if random.dog is down it uses the Dog CEO API, and if everything is down it shows a cartoon pup.

Each day also gets a silly title, like "Chief Snack Inspector". The list is near the top of the script in `index.html`.

## Adding your own photos

Just upload them to the `photos/` folder. There's no list to edit; the page finds them by itself.

On GitHub (easiest from a computer): open the `photos` folder → **Add file** → **Upload files** → drag them in → **Commit changes**. They're live in a minute or two.

- **Formats:** JPG, PNG, GIF, WEBP, or MP4 videos. iPhone HEIC photos won't display in most browsers, so export as JPG first. MOV videos play on iPhones but not on all Android phones, so MP4 is safer.
- **Size:** under about 2 MB per photo loads quickly. Keep videos short.
- **Captions:** the file name becomes the caption. `saw-a-ghost_unbothered.jpg` shows as "Saw a ghost unbothered". Camera names like `IMG_1234.jpg` get a random silly title instead.

The schedule settings (`OWN_START_DAY`, `OWN_MIN_GAP`, `OWN_MAX_GAP`) are in `index.html` if you ever want your photos to show up more or less often.

## Hosting

GitHub Pages: **Settings → Pages → Deploy from a branch → `main` / root**.
