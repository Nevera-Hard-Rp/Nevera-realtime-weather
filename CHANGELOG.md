# Changelog

All notable changes to **Nevera Realtime Weather** are documented in this file.

The recommended convars are `my_sync_*` (and `disable_fog`). Older
`weather_*` names remain as compatibility aliases only.

---

## [1.3.0] - 2026-12-20

**Advanced Dynamic Weather Engine.** Fully backwards compatible with 1.2.2: every export, command, event,
`my_sync_*` convar, `weather_*` alias and the ACE `nevera.weather` still exist and return the same values.

### Added

- **Snow engine** (`my_sync_snow`, default on): snow strength 0..1 from the real snow amount (or a per-code fallback),
  snow stays on the ground for a while after snowfall, tracks follow the ground, storm snow becomes `BLIZZARD` with strong wind or low visibility.
- **Rain engine** (`my_sync_rain`, default on): explicit rain level from the real rain amount, dry weather never gets rain,
  thunder only for thunderstorm codes, optional visibility fog (`VisibilityFog`).
- **Snow Engine v2** (experimental, **off by default**, `my_sync_snowv2` / `Config.SnowEngineV2`): density, fall speed,
  wind slant, brightness and visibility of falling snow. When snow ends or the resource stops it writes configured restore values
  back (assumed vanilla numbers, not read from the game); exact restoration of the original look is not guaranteed.
- **Optional Open-Meteo snow depth** (**off by default**, `my_sync_openmeteo`): snow depth and soil temperature for the place
  OpenWeatherMap resolved. Off means no call at all; on failure the estimate takes over; unknown is never shown as 0 cm.
- **Interior handling**: outdoor snow stays visible through windows of MLO/IPL interiors, shells and `Config.InteriorZones` stay dry.
- **18 new read-only server exports**: `getWeatherSnapshot`, `getRealWeather`, `getWeatherState`, `getSnowIntensity`, `getSnowDepth`,
  `getSnowCoverage`, `isSnowing`, `hasSnowOnGround`, `getRainIntensity`, `getWindSpeed`, `getWindDirection`, `getWindGust`,
  `getVisibility`, `getGroundTemperature`, `isFreezing`, `getIceRisk`, `getWeatherSource`, `isWeatherDataStale`.
  New client export `getInteriorState`.
- **New admin commands**: `/weathersnapshot`, `/weatherdebug`, `/snowtest`, `/raintest`, `/windtest`; developer labs `/weatherlab`
  (`my_sync_lab`) and `/snowfx` (`my_sync_snowfx`), both off by default; player command `/weatherclient`.
- **Optional detailed HUD** (`my_sync_huddetails`): visibility, snow strength, snow depth, stale-data warning; unknown values show as `?`.
- **Complete localisation: English, Croatian, German, French, Spanish** in one file, `shared/locales.lua`, used by client and server:
  the HUD, weather names, forced weather names, compass points, every admin reply, `/weatherclient` and the chat prefix.
  `tools/check_locales.lua` checks that all languages have the same keys and placeholders.
- Convars and options documented in README, `config.lua` and `server.cfg.example`.
- Automated tests were added in the private development project. They are not part of this public repository.

### Changed

- **Default medium snow look is now `XMAS`** (`Config.SnowPresetMedium`). The game's `SNOW` weather type blooms the ground almost
  white. Set `Config.SnowPresetMedium = "SNOW"` to get it back; `/setweather SNOW` always forces the real `SNOW` type.
- Public default language is `en`. `my_sync_locale` / `Config.Locale` now accept `en`, `hr`, `de`, `fr`, `es`; before, every value
  except `hr` became `en`. Existing `en` and `hr` setups show the same texts as before.
- The language tables moved out of `realtime_client.lua` and `realtime_server.lua` into `shared/locales.lua`.

### Fixed

- A faulty weather answer with a negative wind speed or gust no longer reaches the HUD, the exports or the clients (it counts as
  missing); a wind direction outside 0-359 is wrapped. Real values are never clamped.
- `getWeatherState().effective.weatherType` now follows the snow preset players actually see (`XMAS` for medium snow), not only the
  1.2.2 OpenWeatherMap id map.
- `getRainIntensity()` follows the rain model when OpenWeatherMap sends a rain code and no millimetre amount, so it is not 0 while it is raining.
- `/snowtest 0` stops falling snow; ground snow still follows the linger / provider rules. The snow-test expiry watcher now refreshes every client without waiting for the next HTTP fetch.
- A missing OpenWeatherMap `dt` is filled with the fetch time so the server and every client accept the same snapshot.
- Invalid forecast fields (text, empty tables, infinities, NaN) no longer throw.
- The client ignores or sanitises hostile snapshots (non-finite clock values, non-numeric temperature or wind, incomplete interior
  zones, unknown forced weather types) instead of throwing.

### Known limits

No flake-size control exists in the game; the `SNOW` type blooms the ground; snow depth and ice risk are modelled or estimated, not
measured; Snow Engine v2 (performance, exact restoration of graphics values) and some wording in de/fr/es are not confirmed over
long sessions. See *Known limits* in the README.

## [1.2.2]

### Added

- Client export `PauseSync(ms)`: stops applying clock and weather for up to 5000 ms, then resumes and re-applies the current state. `PauseSync(0)` resumes immediately. No new loop.

## [1.2.0]

### Fixed

- **Clock now shows the real current time.** Earlier versions set the clock from the
  API field `dt`, which is the *observation time* of the weather station and is often
  5-30 minutes old. The clock is now built from the server's current UTC time plus the
  city offset, so it is accurate to the second.
- **All players see the same time.** Players joining later no longer start from an
  older cached timestamp.
- **No more clock jumps** on every API update, on a failed fetch, or on `/setweather` / `/resetweather`.
- **No slow drift** between updates: the clock is computed from `GetGameTimer()`
  instead of counting `Wait(1000)` ticks.
- **Heavy rain no longer becomes a thunderstorm.** OpenWeatherMap IDs 500-531 now map
  to `RAIN`; lightning only appears for real thunderstorms (2xx). Also applied to the
  farm API (`stormRisk`, `weatherType`).

### Added

- **NUI panel**: the on-screen panel is now HTML, so accented letters
  (č, š, ž, ä, é, ñ...) display correctly. Same position and look as before.
- **Languages**: `my_sync_locale` (`en` default, `hr` included) for the panel, condition
  names, wind compass and admin chat messages. Adding a language = copy one block.
- **No rain indoors**: rain and thunder (and their sound) are suppressed inside MLO / IPL
  interiors, shells and `qs-housing` houses. Toggle with `my_sync_interior` (default `true`).
- **City ID**: optional `my_sync_cityid` to request weather by OpenWeatherMap city ID
  (most precise). City name + country still works as before.
- `/weatherstatus` now also shows the city name returned by the API.
- Server exports `getTzOffset()` and `getLocalTime()`: the city's local time for other
  scripts (shops, markets, opening hours), independent of the server OS timezone.
- Client export `isInsideHouse()` (true when the player is in any detected interior).
- `server.cfg.example` included.

### Upgrading from 1.0.x / 1.1.0

Replace all files (including the new `html/` folder). Optional new convars:

```cfg
set my_sync_locale   "en"
set my_sync_interior "true"
#set my_sync_cityid  ""
```

No other changes to `server.cfg` are required.

---

## [1.1.0]

### Added

- `getFarmWeather()` server export: flat table (`weatherType`, `temp`, `rainMm`, `snowMm`, `humidity`, `clouds`, `windSpeed`, `sunrise`, `sunset`, `forced`, `updatedAt`, `forecast`) for farming / agriculture scripts. Reflects the admin override.
- `getFarmForecast()` server export: 12h outlook (`minTemp`, `maxTemp`, `maxPop`, `rainMm`, `frostRisk`, `stormRisk`, `heatRisk`).
- Cache now stores humidity, cloudiness, rain/snow volume and sunrise/sunset.
- `my_sync_forecast` convar (default `true`): one extra API call per cycle. Set `false` to disable.

### Notes

- No changes to the client, commands or existing exports.

## [1.0.2]

### Added

- Admin commands: `/setweather`, `/resetweather`, `/weatherstatus` (`nevera.weather` ACE)
- Temperature and wind direction on the on-screen panel
- `my_sync_country`, `my_sync_display`, `my_sync_debug`, `my_sync_interval`
- Smooth weather transitions (15 seconds)
- Snow types by intensity (`SNOWLIGHT` / `SNOW` / `BLIZZARD`) with tyre trails and footprints
- Server exports: `getWeatherCache()`, `isOverrideActive()`, `forceUpdate()`, `getLastUpdate()`

### Fixed

- Timezone now follows the configured city (works worldwide, including DST)
- `disable_fog` was documented but ignored — now applied correctly
- HTTPS + URL encoding for city names with spaces or accents
- Clear console messages for HTTP errors (`0` / `401` / `404` / `429`)
- Clock no longer drifts between API updates
- One API call per server (not per player); new players get cached data on join
- Panel duration configurable without editing source
- Config is re-read every cycle (wrong `server.cfg` order recovers on its own)
- No API key ships as a default

### Upgrading from 1.0.0 / 1.0.1

Replace the files, then add if missing:

```cfg
set my_sync_country  "HR"
set my_sync_display  "15000"
set my_sync_debug    "false"

add_ace group.admin nevera.weather allow
```

Old convar names (`weather_api_key`, `weather_city`, …) still work.
`my_sync_timezone` / `weather_timezone` are unused and can be removed.
