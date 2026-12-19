# Next read

**A book recommender that picks your next book by mood, keeps a reading log, and lines up everything you've finished on a bookshelf.**

![Next read: a suggested book shown as a cover, with mood and genre filters](screenshot.png)

**Use it online:** open the GitHub Pages link in the repository's About box (`https://<your-username>.github.io/next-read/`). It works in any modern browser on Windows, macOS, Linux, Android and iOS, and it keeps working offline once it has loaded.

## What it does

- **Suggests a book for your mood.** Pick *For you, Thrilled, Spooked, Escapist, Cozy, Deep, Curious, Inspired to write* or *Quick win*, add a genre or a keyword ("samurai", "Mars", "heist") and set the longest book you're up for. Each pick appears as a coloured cover with the reason it's worth reading.
- **Draws on a canon of about 1,600 titles across 17 genres.** The genres are science fiction, horror, manga and comics, thrillers, LitRPG and progression fantasy, cyberpunk, crime, mystery, general fiction, historical fiction, history, westerns, the American West, writing craft, true crime, psychology, and myth, folklore and science.
- **Understands series.** It never suggests book 3 of a nine-book series. It suggests the series and starts you on book 1. When you finish a book in a series, the next one becomes a "Next in your series" suggestion. The log shows each book's place, for example "Book 2 of 3 · Sprawl trilogy".
- **Keeps a reading log.** Mark a book as *Start reading*, *Save for later*, *Already read* or *Stopped*. Add ratings and notes, and see yearly stats: books finished, hours read, average rating and genre mix.
- **Shows your bookshelf.** Finished books stand on a shelf as spines coloured by genre and sized by length. Click a spine to rate it.
- **Learns your taste.** Ratings and finished books shape every suggestion: genres and authors you rate highly come up more often, and books you stopped come up less. The shelf adds "Because you loved…" rows, and the *For you* mood sticks to genres you like.
- **Backs up your log.** In the Log tab, *Back up or move your log* copies everything as text that you can paste into another device.

## Install it like an app

- **Android (Chrome):** open the site, then menu ⋮ → *Install app* or *Add to Home screen*.
- **iPhone or iPad (Safari):** Share → *Add to Home Screen*.
- **Windows, macOS or Linux (Chrome or Edge):** click the install icon in the address bar.

Once installed it opens in its own window and works without a connection.

## Privacy

Everything stays in your own browser's storage. There's no account, server, tracking or cookie banner. Clearing your browser data clears your log, so make a backup now and then.

## Run it locally

It's a single static page. Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole app: layout, styles, the book list and the logic |
| `manifest.webmanifest` | Makes it installable as an app |
| `sw.js` | Service worker that caches the app for offline use |
| `icon-*.png` | App icons |

## Publish your own copy on GitHub Pages

1. Fork this repository, or push it to your own account.
2. On GitHub, go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to *Deploy from a branch*, choose `main` and `/ (root)`, and click **Save**.
4. After about a minute the site is live at `https://<your-username>.github.io/next-read/`.

## Credits

The book list, rankings and one-line reasons come from a research report that drew on critics' and readers' polls, including the Guardian's 2026 list of the 100 best novels, the CWA and MWA all-time lists, the Western Writers of America surveys, and Booker, Pulitzer, Hugo and Nebula winners. Reading times are estimates at 250 words a minute.

## License

MIT. See [LICENSE](LICENSE).
