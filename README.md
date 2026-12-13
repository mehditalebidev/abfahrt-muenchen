# Abfahrt München

A "when do I leave" departure board for any stops and lines in the MVV area (U-Bahn, S-Bahn,
tram, bus, regional bus). Each departure tells you when to leave, from your walk time.

Live: https://abfahrt-muenchen.wasmer.app (Wasmer Edge)

- **Cards**: each card is one stop + one or more line directions (MVG's `H`/`R` direction
  from `lineId`) + your walk time. Up to 8 cards, from any number of stops.
- **Get there via**: a card can name another card as a feeder (e.g. an S-Bahn at a station via
  a bus from the stop near your home). Feeder trips are matched to the target stop by
  `tripId`; later trips use the median ride time of matched ones. Each departure then says
  walk or ride, whichever lets you leave later.
- **Boards**: up to 12 boards per browser (localStorage `abfahrt-muc:v2`), switched from the
  menu on the board name or keys `1–9`. Each board also lives in its own URL hash
  (`#b=…`, base64url JSON), so the link button shares/restores one board. Opening a link to
  a board you don't have shows it as "shared" with *Add to my boards*; on a first visit the
  link simply becomes your board. No accounts, no database.

## Files

- `public/`: the page (plain HTML/CSS/JS, no build step)
- `src/worker.js`:
  - `/api/stops?q=` stop search
  - `/api/nearby?lat=&lon=` closest stops
  - `/api/stop?id=` lines at a stop with directions/destinations
  - `/api/departures?s=id~TYPES,…` departures for several stops at once, 15 s cache
  - `/api/notices?lines=&stops=` MVG disruption notices, 5 min cache
  - `/api/weather?lat=&lon=` Open-Meteo, 10 min cache

MVG's API is unofficial and returns at most 100 departures per request.

Keys: `B` boards menu, `1–9` switch board, `E` edit board, `F` fullscreen, `R` refresh, `←/→` notices.

```sh
npx wrangler dev      # local, http://localhost:8787
npx wrangler deploy   # publish
```

Wasmer Edge runs the same worker under WinterJS. `scripts/build-wasmer.mjs` writes
`dist/index.js`: `src/worker.js` plus the `public/` files embedded in place of the `ASSETS`
binding. Rebuild before every deploy:

```sh
node scripts/build-wasmer.mjs && wasmer run . --net   # local, http://127.0.0.1:8080
node scripts/build-wasmer.mjs && wasmer deploy --non-interactive
```

To deploy to your own Wasmer account, edit `app.yaml`: set `owner` to your Wasmer user name, change
`name`, and remove `app_id`.

Data: departures, stops and notices from the unofficial MVG API; weather from
[Open-Meteo](https://open-meteo.com). This project is not connected to MVG or MVV.

## License

MIT, see `LICENSE`.
