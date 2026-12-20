# Nevera Realtime Weather & Clock

<div align="center">
  <a href="https://i.imgur.com/AFVsMIi.png" target="_blank" rel="noopener noreferrer">
    <img src="https://i.imgur.com/AFVsMIi.png" alt="Nevera Realtime Weather" width="100%">
  </a>
</div>

<p align="center">
  <a href="https://github.com/Nevera-Hard-Rp/Nevera-realtime-weather" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/version-1.3.0-blue.svg" alt="Version"></a>
  <a href="LICENSE" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License"></a>
  <a href="https://fivem.net" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/FiveM-standalone-orange.svg" alt="FiveM"></a>
  <a href="https://github.com/Nevera-Hard-Rp/Nevera-realtime-weather" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/dependencies-none-brightgreen.svg" alt="Dependencies"></a>
</p>

A lightweight FiveM script that synchronizes **real-world weather and time**
in-game using OpenWeatherMap data. Built for roleplay servers that want
authentic conditions instead of randomly cycling weather.

Pick a city anywhere on the planet. If it's raining there, it rains on your
server. If it's 21:37 there, it's 21:37 in game — for every player.

📖 **Documentation:** <a href="https://nevera-hard-rp.com/Nevera-Docs/#/docs/weather/overview" target="_blank" rel="noopener noreferrer">nevera-hard-rp.com/Nevera-Docs</a>

---

## 🎯 Philosophy

- **Real-world simulation first** — the weather is not random, it is real
- **Zero player intervention** — players cannot change anything
- **Admin control when you need it** — one command for events, then it returns
  to reality on its own
- **Light on the API** — one API call per server and interval, no per-player polling

---

## ✨ Features

- **Worldwide** — any city, any timezone, no timezone configuration
- **Automatic DST** — summer and winter time come from the API
- **Accurate clock** — the real current time of your city, to the second, identical for every player
- **Detailed weather mapping** — around 40 OpenWeatherMap condition IDs mapped
  individually, so drizzle, moderate rain and a thunderstorm each look different
- **Smooth transitions** — the sky fades between states over 15 seconds
- **Real wind direction** — wind follows the actual bearing from the API
- **Snow effects** — tyre trails and footprints enable automatically
- **On-screen panel** — time, conditions, temperature and wind, top-left (NUI, full Unicode)
- **Languages** — English, Croatian, German, French and Spanish built in, add your own in one block
- **No rain indoors** — MLO / IPL interiors, shells and `qs-housing` stay dry and quiet
- **Farm / agriculture API** — current conditions and a 12h outlook (frost, storm, heat risk) for farming scripts
- **Local-time exports** — the city's local time for shops, markets and opening hours
- **Admin override** — force any weather type for a set duration, with automatic
  return to real conditions
- **Resilient** — retries on failure, keeps last known data, explains errors clearly
- **No dependencies** — ESX, QBCore, QBox or standalone

**New in 1.3.0 — Advanced Dynamic Weather Engine** (everything is backwards compatible, see *Compatibility*):

- **Snow engine** — snow strength from the real snow amount, snow stays on the ground after snowfall, tracks follow the ground
- **Rain engine** — explicit rain level from the real rain amount, dry weather stays dry, thunder only for thunderstorms
- **Snow Engine v2 (optional, off by default)** — flake density, fall speed, wind slant, brightness and visibility
- **Optional Open-Meteo snow depth (off by default)** — real snow depth in cm for the place OpenWeatherMap resolved
- **Interior handling** — MLO/IPL windows show the outdoor snow, shells and custom zones stay dry
- **18 new read-only server exports** (and one client export) for farming, survival, vehicle and shop scripts
- **Five languages in one file** — English, Croatian, German, French, Spanish
- **Detailed HUD (optional)** — visibility, snow strength and depth, stale-data warning
- **Automated tests** — `lua tests/run_all.lua` (development only)

---

## 🔬 Real data and game simulation

The resource joins two different things. Keep them apart when you read its numbers:

| Kind | What | Notes |
|---|---|---|
| **Weather data from a provider** | temperature, wind speed, direction and gust, visibility, condition code, rain and snow amount in mm/h, time zone | OpenWeatherMap's answer for your city. Itself a forecast/analysis product, not a reading from a station in your street. |
| **Modelled data** | snow depth and soil temperature (optional Open-Meteo), 12 h farm outlook | Model output, not a measurement. Unknown stays unknown (`nil`, `?`), never 0. |
| **Estimates by this resource** | how long snow stays on the ground without a provider, `getIceRisk()`, rain and snow intensity 0..1 | Simple role-play rules with tunable numbers in `config.lua`. They are **not physics** and promise no real-world accuracy. |
| **Visual simulation in GTA V** | weather type, rain level, thunder, snow look, flake density, fall speed, wind slant, brightness | The game offers a short list of weather types and a few particle settings. The resource picks the closest look; it cannot reproduce real snow or rain exactly (no flake size, fixed sunrise/sunset, the `SNOW` type blooms the ground). |

Exports that return provider or modelled data say so in their description; exports that return intensities return the tuned 0..1 scale.

---

## 🖼️ Preview

**On-screen panel** — time, conditions, temperature and wind direction

![Panel](https://i.imgur.com/WQPenFf.png)

**Rain**

![Rain](https://i.imgur.com/6e2Bmko.png)

**Clear**

![Clear](https://i.imgur.com/c2LESqA.png)

**Console output on sync**

![Data Sync](https://i.imgur.com/8S7uUxb.png)

**Resource monitor** (measured on 1.2.2)

![Resmon](https://i.imgur.com/B9qORXN.png)

---

## 📦 Requirements

- FiveM server artifacts supporting `fx_version 'cerulean'`
- A free <a href="https://openweathermap.org/" target="_blank" rel="noopener noreferrer">OpenWeatherMap</a> API key
- Outbound HTTPS access from your server

---

## 🚀 Installation

**1.** Download and place the folder in your `resources` directory.

**2.** Get an API key:

- Register at <a href="https://openweathermap.org/" target="_blank" rel="noopener noreferrer">OpenWeatherMap</a>
- Open the **API keys** section of your profile
- Generate a key

> ⚠️ A brand new key can take **up to 2 hours** to activate. A `401` right after
> signing up means the key is fine but not live yet — wait and try again.

**3.** Add to `server.cfg` — put all `set` lines **above** `ensure`:

```cfg
# ---- Nevera Realtime Weather ----
set my_sync_key      "YOUR_API_KEY"   # your OpenWeatherMap key
set my_sync_city     "Split"          # city name
set my_sync_country  "HR"             # ISO country code
set my_sync_interval "10"             # minutes between API calls
set my_sync_display  "15000"          # panel duration in ms, 0 = never show
set my_sync_locale   "en"             # panel + chat language: "en", "hr", "de", "fr" or "es"
set my_sync_interior "true"           # no rain inside interiors
set disable_fog      "true"           # "false" to allow fog
set my_sync_forecast "true"           # 12h outlook for farm scripts (1 extra API call)
set my_sync_debug    "false"          # "true" prints the raw API response

# admin permission for the weather commands
add_ace group.admin nevera.weather allow

ensure Nevera-realtime-weather
```

**4.** Start the server. A successful sync looks like:

```
[nevera-weather] Split: Clouds, 29.6 C, wind 1.6 m/s from 228 deg
```

---

## ⚙️ Configuration

| Convar | Default | Description |
|---|---|---|
| `my_sync_key` | *(empty)* | OpenWeatherMap API key. **Required.** |
| `my_sync_city` | `Barentsburg` | City name. Spaces and accents are handled. Always set your own city (the install example uses Split). |
| `my_sync_country` | `NO` | ISO 3166 country code. Prevents matching the wrong city. Always set it together with the city. |
| `my_sync_cityid` | *(empty)* | Optional OpenWeatherMap city ID (number at the end of `openweathermap.org/city/...`). Wins over city/country. |
| `my_sync_interval` | `10` | Minutes between API calls. Minimum `1`; lower or invalid values are raised to `1`. |
| `my_sync_display` | `15000` | How long the panel stays on screen, in ms. `0` hides it entirely. |
| `my_sync_locale` | `en` | Language of the panel, the weather names and the admin chat messages: `en`, `hr`, `de`, `fr` or `es` (anything else falls back to `en`). |
| `my_sync_interior` | `true` | Suppress rain and thunder inside interiors (MLO, IPL, shells, `qs-housing`). |
| _Interior zones_ | none | `Config.InteriorZones` in `config.lua`: extra spheres `{x,y,z,r}` (r 1-500 m, max 32) where rain, thunder and falling snow are hidden for the player inside (covered areas, custom shells). Follows `my_sync_interior`. |
| _Interior snow view_ | on | `Config.InteriorSnowView`: inside a real-world interior (MLO/IPL with windows) the outdoor snow stays visible through the windows; no tracks indoors; rain is hidden in every interior. Shells under the map and zones show no snow. |
| `my_sync_forecast` | `true` | 12h outlook for the farm API. One extra API call per cycle. |
| `my_sync_snow` | `true` | Snow engine (see `config.lua`): snow strength from the real snow amount, snow stays on the ground for a while after snowfall, tracks follow the ground. `false` = exactly the 1.2.2 behaviour. |
| _Snow look_ | XMAS / BLIZZARD | `Config.SnowPresetMedium` (default `XMAS`) and `Config.SnowPresetStorm` (default `BLIZZARD`) choose the weather type for medium and storm snow; allowed values are `SNOW`, `XMAS` and `BLIZZARD`. The game's `SNOW` type blooms the ground almost white, so `XMAS` is the default since 1.3.0; set `Config.SnowPresetMedium = "SNOW"` to get the bright look back. An admin can always force the real `SNOW` type with `/setweather SNOW`. The game offers only these presets, no flake size control. |
| `my_sync_snowv2` | `false` | **Snow Engine v2 (experimental, off by default):** density, fall speed, wind slant, brightness and visibility of the falling flakes from the real snow amount, the OWM snow code and the real wind (all numbers in `Config.SnowV2`). Needs `my_sync_snow`. Limits: no flake-size control exists in the game, and it shares game settings with the rain, which it puts back (assumed vanilla values) when snow ends. |
| `my_sync_rain` | `true` | Rain engine: explicit rain level from the real rain amount, no rain in dry weather, thunder only for thunderstorm codes. `false` = exactly the 1.2.2 behaviour. Tuning in `config.lua` (`RainRateFull`, `RainMinLevel`, `ThunderMinLevel`, `VisibilityFog`, `FogBelowMeters`). |
| `my_sync_huddetails` | `false` | Extra HUD lines: visibility, snow strength, snow depth, stale-data warning. Unknown values show as `?`, never as 0. |
| `my_sync_openmeteo` | `false` | Optional Open-Meteo snow-depth provider. **Off = no call to Open-Meteo at all.** On = snow depth for the place OpenWeatherMap resolved replaces the time-based ground-snow estimate while fresh (modelled data, not a measurement). If it fails or goes stale the estimate takes over; the depth is shown as unknown, never as 0 cm. |
| `my_sync_openmeteo_key` | empty | Optional commercial Open-Meteo key (`set`, never `setr`). The free tier is for **non-commercial use only**; commercial servers need their own plan. Never shared, never logged. |
| `my_sync_openmeteo_model` | empty | Optional Open-Meteo model name. Empty = their default. |
| `my_sync_tzoffset` | *(auto)* | Manual UTC offset **in seconds**. Only set this if the automatic value is wrong. |
| `disable_fog` | `true` | Replaces fog with overcast. Useful where fog is rare. |
| `my_sync_debug` | `false` | Prints the full API response to console. |
| `my_sync_lab` | `false` | Developer only: enables the `/weatherlab` native test lab (admin ACE `nevera.weather`). Leave it off in production. |
| `my_sync_snowfx` | `false` | Developer only: enables the experimental `/snowfx` particle lab (admin ACE `nevera.weather`). Leave it off in production; the game gives no flake-size control, so the lab is not part of the normal snow look. |

**Other convars**

| Convar | Default | Description |
|---|---|---|
| `nevera-realtime-weather_versioncheck` | `1` | `0` turns the one-time GitHub version check off (see *Version check*). The name follows the resource folder name, lower case. |

**Legacy aliases (1.2.2, still read, compatibility only):** `weather_api_key` (= `my_sync_key`), `weather_city` (= `my_sync_city`),
`weather_debug` (= `my_sync_debug`), `weather_disable_fog` (= `disable_fog`) and `weather_update_interval` (milliseconds, = `my_sync_interval` in minutes).
The new `my_sync_*` name always wins. Use the new names in new setups.

Convars that cannot be set in `config.lua`: `my_sync_key`, `my_sync_openmeteo_key`, `my_sync_lab`, `my_sync_snowfx`. Everything is documented in `server.cfg.example`.

### config.lua and priority

`config.lua` holds the **default** values (city, interval, language, ...). It is
loaded on the server only and never sent to players. A convar in `server.cfg`
always wins over it, so existing setups keep working unchanged.

Priority, highest first:

1. new convar (`my_sync_*`, `disable_fog`)
2. legacy alias (`weather_*`), compatibility only
3. `config.lua`
4. built-in fallback, used if a value in `config.lua` has the wrong type
   (a warning is printed once in the console)

**The API key is never stored in `config.lua`.** It stays in `server.cfg`
(`set my_sync_key`). Convars are still re-read on every fetch.

### Choosing a city

Always pair the city with a country code. `Split,HR` is Split in Croatia —
without `HR` the API may return a different Split entirely. Same for
`San Juan,PR`, `Tallahassee,US`, `Valencia,ES`.

The timezone is derived from the API response for that city, so **you never
configure a timezone**. Set the city correctly and the clock is correct.

### Keep your key private

Don't commit the API key, don't show it on stream, and don't type `my_sync_key`
alone in the console (it prints the value). If a key is exposed, delete it in
your OpenWeatherMap profile and generate a new one.

---

## 🛠️ Admin Commands

Everything below requires the `nevera.weather` ACE permission and also works from the
server console, except `/windtest`, `/raintest`, `/weatherlab` and `/snowfx`, which act on your own client and
therefore need you in game. `/weatherclient` is a client command without ACE: it prints your own diagnosis to the chat.

| Command | Description |
|---|---|
| `/setweather <TYPE> [minutes]` | Force a weather type. Whole minutes, default 30, max 720 (decimals are rounded down). |
| `/resetweather` | Cancel the override immediately and resync. |
| `/weatherstatus` | Show real conditions and override state. |
| `/weathersnapshot` | Print all cached data (incl. gust, visibility, pressure) to the server console. |
| `/windtest` | In game only: sends wind headings 0/90/180/270 for calibration, prints readbacks to F8. |
| `/raintest <0..1 \| thunder \| fog \| off> [s]` | Admin calibration: shows a chosen rain level / thunder / fog on your own client only, then restores the real weather. |
| `/snowtest <0..1 \| blizzard \| off> [min]` | Admin (ACE): server-wide test of the snow strength for all players. `blizzard` = full strength with storm wind in the snow model (BLIZZARD even when the real wind is calm). Expires on its own (default 10, max 60 min); ended by `off` or `/resetweather`. |
| `/weatherdebug` | Admin: prints every value the v1.3 exports return, one per line (`nil (unknown)` when not known). |
| `/weatherlab` | Developer test lab for snow/wind natives. Off unless `set my_sync_lab "true"`. |
| `/snowfx` | Developer lab for the experimental snow particle effect. Off unless `set my_sync_snowfx "true"`. Not part of the normal snow look. |
| `/weatherclient` | Any player: prints what this client currently applies (weather type, snow, rain, interior detection, engine state) in your language. |

**Available types:**
`CLEAR` `EXTRASUNNY` `CLOUDS` `OVERCAST` `CLEARING` `RAIN` `THUNDER`
`FOGGY` `SMOG` `SNOW` `SNOWLIGHT` `BLIZZARD` `XMAS` `NEUTRAL` `HALLOWEEN`

**Examples:**

```
/setweather BLIZZARD 45
/setweather FOGGY
/resetweather
```

While an override is active, real-time sync pauses and the panel shows which
admin set it. When the timer expires, the script returns to real weather on its
own.

### Granting permission

```cfg
add_principal identifier.license:YOUR_LICENSE group.admin
add_ace group.admin nevera.weather allow
```

> **QBCore:** being a QBCore admin does **not** grant ACE. You still need
> `add_principal` / `add_ace` as above.

> There is no command to change the clock. Time always follows the real world.
>
> GTA V draws sunrise and sunset at fixed in-game hours (roughly 06:00 and 20:00) for
> every day of the year. The clock is exact, but in winter it can still look bright
> in game after the real sunset. This is an engine limitation.

---

## 🌍 Language and translation

Built-in languages: **English (`en`, default), Croatian (`hr`), German (`de`), French (`fr`), Spanish (`es`)**.
Pick one in `server.cfg` (or `Config.Locale` in `config.lua`; the convar wins):

```cfg
set my_sync_locale "de"   # en | hr | de | fr | es
```

What is translated: the whole on-screen panel (labels, weather names, forced weather names, compass points),
every admin command reply (`/setweather`, `/resetweather`, `/weatherstatus`, `/snowtest`, `/raintest`, `/windtest`,
`/weatherdebug`, ...), the `/weatherclient` diagnosis and the chat prefix. `"DE"`, `" de "` and `"de-AT"` all mean `de`;
an unknown value means `en`.

What stays English on purpose: the server console log lines, the F8 output of the `/weatherlab` and `/snowfx`
developer labs, and the words an admin types (`thunder`, `fog`, `off`, `blizzard`, the weather type names).

To add your own language, open `shared/locales.lua`, copy the whole `en = { ... }` block, rename it (for example `it`),
translate only the **right-hand side**, add the code to `NeveraLocale.languages` and run the checker:

```
lua tools/check_locales.lua
```

It reports missing or extra keys and any `%s` / `%d` / `%.1f` placeholder that differs from English.
Keep the placeholders in the same order. The `cond.*` keys are OpenWeatherMap values: translate the text, not the key.

The panel is rendered with NUI, so accented letters display correctly. To move or
restyle it, edit `#hud` in `html/index.html`.

---

## 🔌 Exports

All exports of 1.2.2 are unchanged and return the same values. Server exports are called from server scripts, client exports from client scripts.

### Server exports (since 1.2.x, unchanged)

```lua
exports['Nevera-realtime-weather']:getWeatherCache()     -- full cached table
exports['Nevera-realtime-weather']:isOverrideActive()    -- boolean
exports['Nevera-realtime-weather']:forceUpdate()         -- trigger a fetch now (60 s cooldown)
exports['Nevera-realtime-weather']:getLastUpdate()       -- unix timestamp
exports['Nevera-realtime-weather']:getTzOffset()         -- city UTC offset in seconds (DST included), nil before first fetch
exports['Nevera-realtime-weather']:getLocalTime()        -- city local time as os.date("*t") table, nil before first fetch
exports['Nevera-realtime-weather']:getFarmWeather()      -- flat table for farming scripts (respects admin override)
exports['Nevera-realtime-weather']:getFarmForecast()     -- 12h outlook: minTemp, maxTemp, maxPop, rainMm, frostRisk, stormRisk, heatRisk
```

Example — opening hours in the city's real local time:

```lua
local t = exports['Nevera-realtime-weather']:getLocalTime()
if t and t.hour >= 8 and t.hour < 20 then
    -- shop is open
end
```

### Server exports added in 1.3.0 (read-only)

All of them return copies and never change the weather. `real` = what the API says; `effective` = what players see (admin override and `/snowtest` applied).
`nil` = unknown, `0`/`false` are real values. Wind direction is where the wind blows **from** (OpenWeatherMap convention).
Intensities are 0..1 on a tunable role-play scale, **not physics**.

| Export | Returns |
|---|---|
| `getWeatherSnapshot()` | full read-only copy of the cache: windGust, visibility, feelsLike, pressure, lat, lon, description, revision, ageSec, stale |
| `getRealWeather()` | real table: mapped type, id, temp, wind, gust, visibility, rain/snow mm, fetchedAt |
| `getWeatherState()` | `{ real, effective = {weatherType, forced, snowing, snowIntensity, snowOnGround, rainMm, rainIntensity}, stale, ageSec }` |
| `getSnowIntensity()` | effective strength of falling snow 0..1; `nil` when the snow engine is off |
| `getSnowDepth()` | cm from the Open-Meteo provider while fresh; `nil` = unknown (never a made-up 0) |
| `getSnowCoverage()` | `ground(boolean), source` (`provider` / `estimate` / `override` / `legacy`) |
| `isSnowing()`, `hasSnowOnGround()` | effective booleans |
| `getRainIntensity()` | effective rain 0..1 (same override amounts as `getFarmWeather`) |
| `getWindSpeed()`, `getWindDirection()`, `getWindGust()` | real m/s, degrees FROM, gust or `nil` |
| `getVisibility()` | real API visibility in metres (not the in-game distance) or `nil` |
| `getGroundTemperature()` | Open-Meteo soil temperature in C while fresh, else `nil` |
| `isFreezing()` | real air temperature <= 0 C |
| `getIceRisk()` | ESTIMATE: `high` / `medium` / `low` / `none` from temperature, rain and humidity |
| `getWeatherSource()` | `{ weather, ground, override, snowTest }` |
| `isWeatherDataStale()` | last good fetch older than two intervals |

You can print every one of them with `/weatherdebug` (admin).

### Client exports

```lua
exports['Nevera-realtime-weather']:isInsideHouse()       -- true inside any detected interior (since 1.2.x)
exports['Nevera-realtime-weather']:PauseSync(ms)         -- stop applying clock and weather for up to 5000 ms, then resume; PauseSync(0) resumes at once (since 1.2.2)
exports['Nevera-realtime-weather']:getInteriorState()    -- { inside, blocked, house, interior, shell, zone }: which detector fired (new in 1.3.0)
```

### Events

| Event | Side | Description |
|---|---|---|
| `realtime:sendWeather` | server → client | The state snapshot (time, weather, wind, snow, rain, settings, admin override). Sent to everybody after each fetch and to a joining player. Contains no API key. Other scripts may listen to it with `AddEventHandler`. |
| `realtime:getWeather` | client → server | A client asks for the cached snapshot (on join or resource restart). Rate limited to once per 5 s per player; never causes an API call. |
| `housing:setInside` | other script → client | Optional: `TriggerEvent("housing:setInside", house, true/false)` tells the resource that the player is inside a house. |
| `nevera:lab`, `nevera:snowfx`, `nevera:windTest`, `nevera:rainTest`, `nevera:labOwn` | internal | Used by the admin test commands. Not an API; do not trigger them from other scripts. |

---

## 🔧 Advanced options (`config.lua` only)

These have no convar; edit `config.lua` and restart the resource. All values are tunable role-play numbers, not meteorological constants.

| Option | Default | Description |
|---|---|---|
| `SnowGround` | `true` | Snow stays on the ground for a while after snowfall (only while it is cold). |
| `SnowLingerHours` | `6` | How long ground snow lingers after the last snowfall (lost on a server restart). |
| `SnowGroundMaxTemp` | `1.0` | Degrees C: ground snow only lingers at or below this temperature. |
| `SnowRateFull` | `5.0` | mm/h of snow that counts as full intensity. |
| `BlizzardWind`, `BlizzardVisibility` | `10.0`, `1000` | Heavy snow with at least this wind (m/s) or less visibility (m) becomes `BLIZZARD`. |
| `SnowPresetMedium`, `SnowPresetStorm` | `XMAS`, `BLIZZARD` | See *Snow look* above. |
| `OpenMeteoMinDepthCm`, `OpenMeteoMaxAgeMin` | `1.0`, `180` | Provider depth that counts as snow, and how old provider data may be before it is ignored (unknown, never 0 cm). |
| `RainRateFull` | `10.0` | mm/h of rain that counts as full intensity. |
| `RainMinLevel`, `ThunderMinLevel` | `0.20`, `0.60` | Lowest rain level for the faintest real rain; lowest rain level during a thunderstorm. |
| `VisibilityFog`, `FogBelowMeters` | `false`, `400` | A dry sky with API visibility below the limit becomes `FOGGY` (`disable_fog` still wins). |
| `InteriorZones` | none | Extra interior spheres, see the table above. |
| `InteriorSnowView` | `true` | See the table above. |
| `SnowEngineV2`, `SnowV2` | `false`, table | Snow Engine v2 and all its numbers (levels, fall speed, wind slant, brightness, visibility, smoothing, restore values). Comments in `config.lua` explain each one. |

## ♻️ Upgrading from 1.2.2

Every export, command, event, `my_sync_*` convar, legacy `weather_*` alias and the ACE `nevera.weather` of 1.2.2 still exist and return the same values;
the real clock is still independent of any override. An automated test runs the original 1.2.2 server next to this one on identical data
(`lua tests/test_p15_compat.lua`, repository only).

**Steps**

1. **Back up** your current `Nevera-realtime-weather` folder (at least `config.lua`) and note your `server.cfg` lines.
2. **Stop** the resource (`stop Nevera-realtime-weather`) or do this while the server is down.
3. **Replace the whole folder** with the 1.3.0 files. Do not mix old and new files: 1.3.0 adds the `client/` and `shared/` folders and `fxmanifest.lua` lists them.
4. **Copy your values into the new `config.lua`** (city, country, interval, locale, ...). Use the new file as the base because it has the new options. Never put your API key in it.
5. **Keep your `server.cfg` lines.** All 1.2.2 convars work unchanged. The key must stay a `set` line, above `ensure`. New convars are optional (see `server.cfg.example`).
6. `refresh`, then `ensure Nevera-realtime-weather`. The console must show the usual `[nevera-weather] <city>: ...` line.
7. Check in game: `/weatherstatus`, then `/weatherdebug` (admin) to see what the new exports return.

**What behaves differently by default**

| Area | 1.2.2 | 1.3.0 | Keep the old behaviour |
|---|---|---|---|
| Snow | type straight from the OpenWeatherMap code | snow engine: strength from the real snow amount, snow stays on the ground, tracks follow the ground | `my_sync_snow "false"` |
| Rain | wet weather handed to the game | explicit rain level, dry weather stays dry, thunder only for thunderstorm codes | `my_sync_rain "false"` |
| Medium snow look | `SNOW` | `XMAS` (the `SNOW` type blooms the ground almost white) | `Config.SnowPresetMedium = "SNOW"` |
| Language | `en` / `hr` only (anything else became `en`) | `en`, `hr`, `de`, `fr`, `es` | your `my_sync_locale` still wins |
| Faulty API wind | passed on as it was | a negative speed or gust counts as missing | none needed |

Everything else new is **off** until you enable it: Snow Engine v2, Open-Meteo, detailed panel, visibility fog, developer labs.

**Rollback:** stop the resource, put the backed-up 1.2.2 folder back, start it. Nothing is written to disk by the resource, so there is nothing to clean up.

## ⚠️ Known limits

Honest list of what the game engine does not allow and what has not been fully confirmed in game:

- **No flake-size control.** GTA V offers weather types and a few particle settings only. Snow Engine v2 changes density, fall speed, slant, brightness and visibility, not the flake size. Those settings are shared with the rain. When snow ends the engine writes back configured restore values (`SnowV2.Restore`, assumed vanilla numbers that were **not read from the game**), so the look afterwards may differ slightly from the game's own defaults, and other scripts that change the same settings may conflict.
- **Ground whiteness comes from the weather type.** The `SNOW` type blooms the ground almost white; `XMAS` (the default) and `BLIZZARD` look different. The resource calls no exposure or bloom native.
- **Sunrise and sunset are fixed in game** (about 06:00 and 20:00 all year). The clock is exact; the light is not.
- **Snow depth is modelled data** from Open-Meteo when you enable it (non-commercial free tier), not a measurement. Without it the ground snow is a time-based estimate.
- **Wind direction** follows the OpenWeatherMap bearing; the +180 degree conversion is the 1.2.2 behaviour and has not been confirmed or refuted in game (`/windtest` helps you check it on your server).
- **Not fully confirmed in game:** Snow Engine v2 performance and behaviour over long sessions (only briefly measured), whether the restore values return exactly the original look, several players at once, the rain look at every level (the scale is a tuned estimate), third-party MLO interiors (use `Config.InteriorZones` if one is not detected), and the French, German and Spanish wording by native speakers.
- **Two weather scripts fight.** Run only one weather script on the server.
- **Free OpenWeatherMap tier** may rate limit (status `429`); the resource keeps the last good data and tries again.

## 🧪 Tests (development only)

You do not need this to run the resource. With a plain Lua 5.4 interpreter, `lua tests/run_all.lua` runs about 1,000 automated checks (compatibility with 1.2.2, API key safety, five languages, snow and rain engines, a three-day simulated soak run). The `tests/` folder is only in the GitHub repository, not in the download (the download keeps `tools/check_locales.lua` for translators). See `docs/development/TESTING.md` in the repository.

---

## 📊 Performance

No performance figure is promised for 1.3.0. What is known:

- **Network:** one API call per interval, whatever the player count (see below). Players never cause API calls.
- **1.2.2 panel (resmon picture above):** about 0.00 ms with the panel hidden and about 0.03 ms visible. That was measured on 1.2.2 only.
- **1.3.0:** the snow and rain engines and the interior checks add work on the client that depends on your server, your interiors and your other scripts.
  Snow Engine v2 is off by default; when you enable it, it was only measured briefly in game and not over long sessions. Please check with `resmon` on **your** server
  before you rely on it, and leave it off if you are unsure.
- `my_sync_display "0"` hides the panel completely.

One API call per interval regardless of player count: about 4,300/month at the
default 10 minutes, or about 8,600/month with the 12h outlook enabled
(`my_sync_forecast`, one extra call per cycle). Both are inside the free tier.
Retries after a failed call, `/resetweather` and override expiry add a few more.

---

## Version check

On start the server asks GitHub once whether this copy is the latest release.
The request is a GET with no body and no information about the server.

Turn it off with:

```
set nevera-realtime-weather_versioncheck 0
```

Then restart the resource. The console stays quiet.

---

## 🧩 Troubleshooting

| Symptom | Cause and fix |
|---|---|
| `status 0` | Outbound HTTPS blocked, firewall, or outdated artifacts. |
| `status 401` | Bad key, or a new key that hasn't activated yet (wait up to 2 hours). |
| `401` on boot, works after `restart` | `set` lines are below `ensure` in `server.cfg` — move them above. |
| `status 404` | Wrong city or country code. |
| `status 429` | Quota exceeded. Increase `my_sync_interval`. |
| Clock off by hours | Wrong city. Set `my_sync_country` or `my_sync_cityid`, or override with `my_sync_tzoffset`. |
| Wrong city in `/weatherstatus` | Use `my_sync_cityid` with the ID from the OpenWeatherMap city page. |
| Rain inside a building | Interior not detected (open-air MLO, custom shell). Report the location; set `my_sync_interior "true"`. |
| No fog | `disable_fog` is `"true"`. Set it to `"false"`. |
| Panel never shows | `my_sync_display` is `0`, or the API hasn't responded yet. |
| Weather won't stay | Another weather script is fighting this one. Run only one. |
| Admin command denied | ACE not set, or QBCore admin without ACE — see *Granting permission*. |

Test your key in a browser:

```
https://api.openweathermap.org/data/2.5/weather?q=Split,HR&appid=YOUR_KEY&units=metric
```

Set `my_sync_debug "true"` to print the full API response in console.

---

## 🙏 Data attribution

Weather data: [OpenWeatherMap](https://openweathermap.org). If you enable the optional snow provider, snow depth data is from [Open-Meteo.com](https://open-meteo.com) (CC BY 4.0, non-commercial free tier).

---

## 🤝 Credits

- **Created by:** Nevera
- **For:** Nevera Hard RP Server
- **Weather data:** <a href="https://openweathermap.org/" target="_blank" rel="noopener noreferrer">OpenWeatherMap</a>
- **Platform:** FiveM / Cfx.re

Thanks to **@TheAgentDap**, **@Patronum_Studio**, **@Jota.Fivem** and
**@SrKaiross** for feedback on the forum thread.

## 📄 License

MIT — see <a href="LICENSE" target="_blank" rel="noopener noreferrer">LICENSE</a>.

## 🔗 Links

- <a href="CHANGELOG.md" target="_blank" rel="noopener noreferrer">Changelog</a>
- <a href="https://github.com/Nevera-Hard-Rp/Nevera-realtime-weather" target="_blank" rel="noopener noreferrer">GitHub Repository</a>
- <a href="https://nevera-hard-rp.com/Nevera-Docs/#/docs/weather/overview" target="_blank" rel="noopener noreferrer">Documentation</a>
- <a href="https://nevera-rp.tebex.io/package/7571614" target="_blank" rel="noopener noreferrer">Download (Tebex)</a>
- <a href="https://forum.cfx.re/t/free-nevera-realtime-weather-and-clock-script/5283767" target="_blank" rel="noopener noreferrer">Cfx.re Forum Thread</a>
- <a href="https://openweathermap.org/current" target="_blank" rel="noopener noreferrer">OpenWeatherMap Current Weather API</a>
- <a href="https://discord.gg/k7uADMdFes" target="_blank" rel="noopener noreferrer">Nevera Hard RP Discord</a>

---

*Made in Split, Croatia.*
