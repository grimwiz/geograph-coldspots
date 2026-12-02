# geograph-coldspots

Find which of your own photographs would fill gaps on [Geograph Britain and Ireland](https://www.geograph.org.uk/),
then write them up and submit them — from a single web page that runs in your browser.

Geograph aims to photograph every 1 km grid square of Britain and Ireland and already holds millions of pictures.
Coverage is uneven at the 100 m scale, and a photo library from a holiday or a walk often contains pictures of places
Geograph has never seen. This page reads the GPS position in each of your photos, asks Geograph how many pictures
already exist in that 100 m square, and shows you the emptiest first.

> This is an independent tool. It is not made by, or affiliated with, the Geograph project.
> Please follow Geograph's guidance on [which square to submit to](https://www.geograph.org.uk/help/which_square) — moderators are volunteers.

## What it does

- **Reads a folder of JPEGs** through Chrome's folder picker, read-only. Nothing is uploaded until you press Submit.
- **Works out each photo's grid reference** from its EXIF GPS: Ordnance Survey National Grid via the official
  OSTN15 transformation (agrees with OS's worked example to within 0.2 m), Irish Grid for Ireland. Photos with no GPS,
  or a large recorded GPS error are set aside. A stale fix — a shot, or run of shots, whose position jumps
  kilometres away from the photos either side while those agree with each other (phones do this indoors) — takes the
  position of the nearest photo in time, and the card says so.
- **Shows each photo the right way up**, and the ↺ ↻ arrows on a picture turn one that isn't. The turn is used for the
  vision model, the upload copy and the submission; the original file is never changed. (In an Immich mirror, files
  the mirror made from Immich's already-upright preview but which kept the camera's rotation flag are turned back
  automatically.)
- **Checks Geograph's coverage** once per 100 m square (not once per photo), one request a second, cached in the
  browser for 30 days. Three failures in a row, or any "slow down" reply, stops it until you press Retry.
  The page also keeps its own record of what you've sent: a square you've sent a photo for is asked about again (an
  answer from before you sent would still say it was empty), then daily until Geograph's count goes up, and its cards
  say "you sent …". Sending the same photo twice asks first. "recheck" on a card asks Geograph
  again straight away.
- **Records Geograph's photo ID.** The page can't read Geograph's reply itself: it comes from another site, without the
  headers a browser needs before it lets one site read another's pages. So when you come back from the Geograph tab
  the card's box is ready for you to paste its page into (Ctrl+A, Ctrl+C there); "Mark submitted" keeps the ID and the
  card links to the photo. If you didn't paste it, the ID is filled in from Geograph's search, which lists a new picture
  (awaiting moderation included), by matching its square and title. "It didn't go through" (login page, or a refusal) removes the record. The record lives in this
  browser — the downloaded file and the GitHub Pages copy each have their own — and "Save state…" includes it.
- **Places the subject, not just the camera.** Geograph files a picture under the square of *what it shows*.
  The page shows a map with your camera position (and compass heading, if the phone recorded one), nearby Geograph
  pictures and named OpenStreetMap features; click one, drop a pin, paste a Google Maps link or coordinates, or mark
  the photo as a wide view with no single subject (Geograph then gets only the 4-figure square).
- **Drafts a title and description** with a vision model of your choice (any Ollama server, or anything that speaks
  OpenAI-style chat completions). The prompt includes the grid reference, heading, nearby Geograph titles and
  OpenStreetMap names so the model names real places, plus Geograph's own writing guidance
  ([`skill.php`](https://www.geograph.org.uk/skill.php?mode=description), fetched live), and it flags photos whose
  main subject is people, pets, food or an interior. You check and edit everything before it goes anywhere.
- **Tags the way Geograph does:** geographical contexts chosen from Geograph's live list, an optional subject checked
  exactly against Geograph's live subject list (suggestions are clicked, never accepted by pressing Enter), and
  free-form tags. The model proposes contexts and a subject; anything not on Geograph's lists is dropped or flagged.
- **Submits** in one of two ways:
  - **Submit to Geograph**: sends the photo and all its details to Geograph's `api-submit.php` in a new tab, either
    directly or through a bookmark you click on Geograph (see *Submitting* below). The photo is turned upright if needed and sent no larger than the
    size you choose to release (Settings), with its GPS and date kept.
  - *Website form instead* (fallback): copies the details to the clipboard, saves an upload copy named after
    the subject grid reference (Geograph reads the subject from the file name and the camera position from the GPS
    EXIF), turned upright if the phone stored it rotated, and opens Geograph's submission form. The upload folder
    only ever holds the current upload (the page removes the copies it made earlier), so the file to pick is the
    only photo there.
- Search, device filter (useful when a shared album mixes several people's phones), sorting, and per-folder memory
  of what you have skipped or submitted.

## Getting started

**Use it online:** <https://grimwiz.github.io/geograph-coldspots/> — nothing to download. Or run it from your own copy:

1. Download this repository (green **Code** button → **Download ZIP**) and unzip it. Keep `index.html` and the `lib`
   folder together.
2. Open `index.html` in **Chrome or Edge**. (Firefox and Safari lack the folder picker; the page falls back to a
   plain folder upload, which works but cannot remember the folder between visits.)
3. Press **Open photo folder** and choose a folder of photos. The page reads them and starts checking coverage.
4. Optional: open **Settings** to add a vision model and choose the largest image size to release.
5. To submit, log in on [geograph.org.uk](https://www.geograph.org.uk/) in the same browser.

No installation, server or build step is needed.

### Vision model (optional)

In **Settings**, give an endpoint URL, a model that accepts images (for example `qwen2.5vl`, `gemma3` or
`llama3.2-vision`) and an API key if the server needs one.

- A URL ending in `/api/chat` is spoken to as Ollama; anything else as OpenAI-style `/chat/completions`
  (Open WebUI, LiteLLM, hosted services).
- The server must allow requests from the page: a copy opened from disk sends `Origin: null`, the online version
  sends `https://grimwiz.github.io`. For Ollama, start it with `OLLAMA_ORIGINS=*`; for other servers, allow that
  origin in their CORS settings.
- The online version is served over https, so the browser only lets it reach a model server over https, or one on
  `localhost` (Chrome may ask permission to access devices on your local network). A plain-http server elsewhere on
  your network needs the downloaded copy, or an https address.

### Submitting

**Submit to Geograph** sends the photo and its details to Geograph's `api-submit.php`. Settings offers two ways:

- **Directly** (default): the page posts the photo to Geograph in a new tab. Geograph's login cookies have no
  SameSite setting, so Chrome treats them as Lax and doesn't send them with a post from another site (this page, on
  GitHub Pages or opened from disk). Geograph therefore shows its login form first; log in and it carries on to
  "Submission Successful" with the photo's ID. The page can't read that tab, so paste its text into the card's box and
  press **Mark submitted** (or **It didn't go through** if it refused).
- **Through a bookmark**: drag *Send to Geograph* from Settings to your bookmarks bar once. **Submit to Geograph**
  then opens Geograph in a new tab; click the bookmark there. Running inside Geograph's own site, it asks this page
  for the photo (it asks you before sending), posts it with your login, and tells this page the photo's ID, so there
  is no login and nothing to paste. The photo only ever goes to `https://www.geograph.org.uk`.

**Website form instead** is the fallback, through Geograph's own submission form.

## What leaves your computer

- **Geograph** (`api.geograph.org.uk`): the centre of each 100 m square you have photos in, and coordinates near
  the camera when you press *Write text* or open the map.
- **OpenStreetMap Overpass** (`overpass-api.de`): the camera position, to list named features within 1.5 km.
- **Your vision model**: a 1024 px copy of the photo plus the prompt, only when you press *Write text*.
- **Map tiles** (Esri aerial imagery; OpenStreetMap as an option): the map area you look at.
- **Geograph submission**: the photo and its details, only when you press Submit.
- **Geograph's lists and guidance**: the context and subject lists and the writing guidance are downloaded (no data
  about you is sent) and cached in the browser.

Settings, decisions and drafted text stay in your browser's storage. *Save state…* writes them to a file you choose.
The online version and a copy opened from disk keep separate storage; use *Save state…* / *Load state…* to move
between them.
The page never writes to the photo folder; upload copies go to a separate folder you pick once.

## Notes and limits

- The aerial imagery is not aligned exactly to the OS grid; offsets of 10–20 m are common in remote areas. For a
  subject near a 100 m square boundary, check its position against a surveyed source such as a
  [Historic England listing](https://historicengland.org.uk/listing/the-list/).
- Geograph's text search only finds words in titles and descriptions, so "subject not yet covered" is a hint, not
  proof.
- Google Places is deliberately not used: its terms forbid copying its coordinates into another database.
  You can still paste a location from Google Maps by hand.
- An optional `.immich-mirror.json` manifest in the folder limits the page to the files it lists and names the folder
  after the album; any folder of JPEGs works without one.

## Licence

MIT — see [LICENSE](LICENSE). Bundled third-party components and data are listed in
[THIRD-PARTY.md](THIRD-PARTY.md) with their own licences.

## Support

If this helps you contribute, please consider [donating to Geograph](https://www.geograph.org.uk/help/donate),
the volunteer-run charity that hosts and moderates every picture.

If you'd also like to support this tool, you can [make a donation to its author](https://donate.stripe.com/aFa14o8Fv4waa8Td4mbV600).
