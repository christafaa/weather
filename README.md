# Weather

A weather app for iPhone and Android that runs as a web app. It has sharp radar for the past hour and the hours ahead, a 10-day forecast you can open hour by hour, and weather alerts, all on one page with no ads.

**Open it:** https://christafaa.github.io/weather/

## Add it to your phone

Open the address above on the phone, then follow the steps for your browser.

### iPhone

- **Safari:** tap Share, then Add to Home Screen. Keep Open as Web App on, then tap Add.
- **Chrome:** tap the Share icon in the address bar, then Add to Home Screen, then Add. This needs iOS 16.4 or later.

### Android

- **Chrome** (Pixel and most other phones): tap the three dots, then Add to Home screen, then Install or Create shortcut, whichever it offers.
- **Samsung Internet** (Galaxy phones): tap the menu with three lines, then Add page to, then Home screen.
- **Firefox:** tap the three dots, then Add to Home screen.

Button names can differ a little between versions.

### Then, on any phone

Open it from the new icon. The first time, it asks to use your location. If you say no, you can pick a city instead. An iPhone may ask again when you refresh, because it forgets the answer after about a day.

The app needs an internet connection to open.

## What it does

- **Radar:** the edges of rain and snow stay sharp however far you zoom in. Press play to watch it move. Tap the map for full screen, and swipe up on the bar with the play button to leave it.
- **How far it sees:** the past hour in the US, plus a forecast for about the next 15 hours in the lower 48 states. Elsewhere, the past two hours, wherever there's radar.
- **The next 24 hours in a sentence:** when rain or snow starts or stops, or how warm or cold it gets.
- **10 days:** tap a day for its temperatures, chance of rain or snow, sunrise and sunset. Drag across the chart to read any hour. Every chart uses the same scale, so days are easy to compare.
- **Alerts:** warnings, watches and advisories from the National Weather Service, for the US and its territories.
- **Your places:** opens on your location or on a city you pick. Star a city to keep it as a favorite.
- **Stays current:** refreshes every 10 minutes while it's open. Pull down from the top of the page, or tap the arrow, to refresh right away. The radar waits until you've stopped using it.
- **The sky at the top:** matches the weather right now. On clear nights it shows the moon's real phase.
- **Light or dark:** follows the phone.
- **Units:** °F and mph, or °C and km/h.

There are no accounts, no ads and no tracking. Your cities and settings stay on your phone. Your location is rounded to about 100 yards, and it goes only to the services listed under Data, to get the weather and map for where you are.

## Files

- `index.html`: the whole app
- `font.woff2`: the typeface, [Overpass](https://github.com/RedHatOfficial/Overpass), cut down to the characters the app uses
- `icon.png`: the Home Screen icon

There is no build step. Push a change to `main` and the live app updates in a minute or two. Phones look for a new version each time the app opens or refreshes, and switch to it on their own.

To try a change first, run `python3 -m http.server` in this folder and open http://localhost:8000.

The settings you're most likely to want to change, such as how often the app refreshes and how far in the radar starts, are at the top of the script in `index.html`.

## Data

The app gets everything straight from these services. They're free, and none of them needs a key.

- **Forecast and city search:** [Open-Meteo](https://open-meteo.com/), for non-commercial use, with a daily limit.
- **Alerts:** the [National Weather Service](https://www.weather.gov/). It also names the town you're in when you're in the US.
- **Radar, past hour:** the National Weather Service, for the US and southern Canada.
- **Radar, everywhere else:** [RainViewer](https://www.rainviewer.com/), for personal use. It has to be credited.
- **Radar, hours ahead:** NOAA's HRRR model, served by Iowa State University's [Iowa Environmental Mesonet](https://mesonet.agron.iastate.edu/). It's a prediction, so treat it as a guide.
- **Map:** [OpenFreeMap](https://openfreemap.org/), with data from OpenMapTiles and OpenStreetMap, drawn with [MapLibre](https://maplibre.org/), which loads from jsDelivr.

This is not an official weather service. In dangerous weather, follow the National Weather Service and your local officials.
