# liturgy-display

Bring the Church's day into your home, on a **photo frame**, wall tablet, kitchen dashboard or **TV**.
It shows today's feast in its liturgical colour, the Saint of the Day, the day's Gospel with Bishop
Barron's reflection, an Advent wreath that lights itself, and a reminder before every Holy Day of
Obligation.

### On a photo frame, tablet or dashboard

![The card on Gaudete Sunday: rose bar, today's Gospel, and an Advent wreath with three candles lit](docs/card-advent.png)

### On a TV

![The demo home screen on Gaudete Sunday: Advent wreath, a rose glow, and today's celebration under the clock](docs/tv-advent.png)

## What's inside

| | What it is | Where |
|---|---|---|
| **The Worker** | Gathers the day's liturgy from trusted Catholic sources. Runs on Cloudflare's free plan. | [`src/`](src) |
| **The card** | A touch card for photo frames and dashboards. | [`web/`](web), [how to add it](#photo-frame-or-dashboard) |
| **The TV version** | A line, colour glow and reading panel driven by the remote. | [`tv/`](tv), [how to add it](#tv) |

Both screens are plain JavaScript with no libraries, and run on old Android devices. One Worker can
feed all of your screens.

## What it shows

- **Today's celebration**, e.g. *Saint Elizabeth of Hungary, Religious*, with its rank (Memorial,
  Feast, Solemnity…), a bar in the liturgical colour, any optional memorials, the season and psalter
  week, the Rosary mysteries of the day, and the Sunday/weekday lectionary cycle.
- **Tap the card for the day's reading**, in two tabs:
  - **Saint of the Day**: the story and reflection from Franciscan Media, with the saint's
    picture. If Franciscan Media writes about a different saint than the calendar's, it uses Vatican
    News instead.
  - **Gospel & Reflection**: the day's Gospel (NRSV-CE) and Bishop Barron's reflection from Word on Fire.

  The Church's calendar decides which tab comes first. On a saint's memorial or feast you see the
  saint. On Sundays, solemnities and plain weekdays you see the Gospel.
- **Advent wreath**: one more candle each Sunday of Advent (violet, violet, rose for Gaudete,
  violet), and all four plus the white Christ candle through the Christmas season.
- **Holy Day of Obligation reminder** from 3 PM the day before until noon on the day. In the US
  it knows when the obligation is lifted, for example when Jan 1, Aug 15 or Nov 1 falls on a
  Saturday or Monday.

## Set up the Worker (about 10 minutes)

You need [Node.js](https://nodejs.org) and a free [Cloudflare](https://dash.cloudflare.com/sign-up) account.

```bash
git clone https://github.com/willburenheide/liturgy-display
cd liturgy-display
npm install
npx wrangler dev        # try it at http://localhost:8787
npx wrangler deploy     # put it online: https://liturgy-frame.<you>.workers.dev
```

Open the address `deploy` prints: the demo page shows the card working.

## Photo frame or dashboard

With the Worker running, put the card on your own page:

```html
<link rel="stylesheet" href="https://liturgy-frame.<you>.workers.dev/liturgy-card.css">
<div id="liturgy"></div>
<script src="https://liturgy-frame.<you>.workers.dev/liturgy-card.js"></script>
<script>
  LiturgyCard.mount(document.getElementById('liturgy'), {
    api: 'https://liturgy-frame.<you>.workers.dev'
  });
</script>
```

Card options: `key` (if you set an access key), `holyDays: false`, `wreath: false`,
`onOpen` / `onClose` (to pause a screensaver while someone is reading). Change the `--lc-*`
colours in `liturgy-card.css` to match your dashboard. Dark mode follows the device setting.

![The evening before the Immaculate Conception: a banner says tomorrow is a Holy Day of Obligation](docs/holy-day-reminder.png)

## TV

The TV version is one file, [`tv/web/liturgy-tv.js`](tv/web/liturgy-tv.js), made for the web-based home
screens people build for Android TV, Google TV and Fire TV. Under the clock it shows a line with
today's feast, and the screen takes on a soft glow in the day's colour. One button opens the Saint of
the Day and the Gospel in a panel built for the couch.

![The evening before the Immaculate Conception, with a Holy Day of Obligation reminder](docs/tv-holy-day.png)

### Try it

Open `tv/web/index.html` in a browser, or serve the `tv/web` folder. Use the arrow keys and Enter
like a remote. The liturgy line and colour glow work right away.

### Add it to your home screen

```html
<div id="litcal"></div>
<script src="liturgy-tv.js"></script>
<script>
  LiturgyTV.start({ line: document.getElementById('litcal'), api: 'https://liturgy-frame.<you>.workers.dev' });
  // on your "Saint & Gospel" button:
  myButton.addEventListener('click', function () { LiturgyTV.open(); });
</script>
```

Remote keys in the panel: **← →** switch between Saint and Gospel, **↑ ↓** scroll, **OK** or
**Back** close. While the panel is open, keys don't reach your page underneath.

| Option | What it does |
|---|---|
| `line` | The element for the liturgy line. |
| `api` / `key` | The address of [your Worker](#set-up-the-worker-about-10-minutes), for the saint and Gospel (see below). |
| `bridge` | Your Android app's bridge (see below). Found on its own as `window.LiturgyBridge`. |
| `calendar` | Default `nation/US`. Others: `nation/CA`, `nation/IT`… or `""` for the General Roman Calendar. |
| `glow` | `false` to turn off the colour glow, or an element to use for it. |
| `wreath` | `false` to turn off the Advent wreath, or an element to put it in (default: top-left corner). |
| `holy` | The element the Holy Day reminder goes in (default: under the line). |

Also available: `LiturgyTV.openSaint()`, `openGospel()`, `close()`, `isOpen()`, `today()`, `refresh()`.

### The saint and the Gospel: pick one way

Franciscan Media's and Word on Fire's feeds don't let web pages read them directly, so the panel
needs some help. Choose one:

1. **The Worker** (easiest, works anywhere). [Set it up](#set-up-the-worker-about-10-minutes) and pass
   its address as `api`. The Worker reads the sources and caches the answers. It also adds Vatican
   News for saints Franciscan Media doesn't cover that day.
2. **The Android bridge** (no server). If your home screen runs in your own Android app's WebView,
   add [`tv/android/LiturgyBridge.kt`](tv/android/LiturgyBridge.kt):

   ```kotlin
   webView.addJavascriptInterface(LiturgyBridge(this, webView), "LiturgyBridge")
   ```

   The app fetches the feeds for the page. It can only reach those publishers' pages.

Without either one, everything else still works, and the panel explains what's missing.

## Worker settings (`wrangler.jsonc`)

| Setting | What it does |
|---|---|
| `CALENDAR` | Which national calendar. Default `nation/US`. Others: `nation/CA`, `nation/IT`, `nation/NL`… ([list](https://litcal.johnromanodorazio.com/api/v5/calendars)), or `""` for the General Roman Calendar. |
| `TIMEZONE` | Your time zone, so tomorrow's reading is fetched before midnight. |
| `LITURGY_KV` | Optional storage, so the Worker asks the sources less often. Instructions are in the file. |
| `ACCESS_KEY` | Optional secret (`npx wrangler secret put ACCESS_KEY`). Without it, anyone with the address can use your Worker. That's harmless because everything is public, but the key keeps your free quota for yourself. |

## The API

Both routes take an optional `?date=YYYY-MM-DD` (within 3 days of today) and send CORS headers, so any page can call them.

- `GET /api/liturgy`: `{ date, celebrations: [{ name, grade, rank, color, season, psalter, obligation }], extra: { rosary, sundayCycle, weekdayCycle } }`
- `GET /api/daily`: `{ date, day, sunday, saint: { title, image, blocks, source, link } | null, gospel: { reference, gospel, reflection, author, source, link } | null }`

## Sources, and being a good neighbour

This project stores no texts itself. Each day it reads them from their publishers and always shows their names:

- **Liturgical Calendar API**: [litcal.johnromanodorazio.com](https://litcal.johnromanodorazio.com), open source, by Fr. John Romano D'Orazio
- **liturgy.day**: Rosary mysteries and lectionary cycles ([liturgy.day](https://liturgy.day), open source)
- **Franciscan Media**: [Saint of the Day](https://www.franciscanmedia.org/saint-of-the-day/)
- **Vatican News**: [Saints](https://www.vaticannews.va/en/saints.html)
- **Word on Fire**: [Daily Gospel Reflections](https://www.wordonfire.org/reflections/) by Bishop Robert Barron

Please keep the credit lines, and keep this for home and parish use. These ministries publish
their work freely, and we want to stay good guests on their sites. The Worker caches each answer
for hours, so a whole household's screens make only a few requests a day. If you want to use their
text in anything commercial, ask the publisher first.

Their pages sometimes change. If the saint or Gospel stops showing up, please
[open an issue](https://github.com/willburenheide/liturgy-display/issues).

## Credits

The card first ran on a family photo-frame dashboard built on Wes Bos's
[photo-frame-dashboard](https://github.com/wesbos/photo-frame-dashboard). The TV version first ran on
the home screen of [couch-tv](https://github.com/Seagey/couch-tv) by Seagey. They're shared here for
anyone in the Church building something similar. (This repo used to be two: `liturgy-frame` and
`liturgy-tv`.)

*Ut in omnibus glorificetur Deus.* That in all things God may be glorified (Rule of St. Benedict 57). MIT licensed.
