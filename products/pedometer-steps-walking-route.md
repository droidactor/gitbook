---
description: "How Dotori Pedometer shows today's steps and measurement status on its first screen, keeps daily step history, saves named walks with routes, and replays them on Google Maps, plus the limits to know first."
---

# Pedometer App for Daily Steps and Routes

[![Google Play QR + Dotori Pedometer](https://droidactor.github.io/assets/banner/en/pedometer-qr-gitbook.png)](https://play.google.com/store/apps/details?id=com.droidactor.pedometer&referrer=utm_source%3Dgitbook)

[https://play.google.com/store/apps/details?id=com.droidactor.pedometer](https://play.google.com/store/apps/details?id=com.droidactor.pedometer&referrer=utm_source%3Dgitbook)

Dotori Pedometer is a pedometer app for Android. Its first screen shows today's steps and the current measurement status. Daily measurement keeps your step history going from one day to the next. A named interval saves a single walk together with its walking route. I built the app, it is free, and your records stay on your phone without an account.

The app has two tabs. Measure shows today's step count and starts daily or interval measurement. Records shows a 7-day bar chart of daily steps and lists your daily and interval records. Each record opens a route on Google Maps with charts of speed, altitude and steps per minute. Settings, behind the gear icon, covers theme, language and screen orientation.

## The Measure tab shows today's steps and the recording status

[![Measure tab with today's steps and automatic daily measurement](https://droidactor.github.io/assets/shots/pedometer/en-US/01-today.webp)](https://play.google.com/store/apps/details?id=com.droidactor.pedometer&hl=en&referrer=utm_source%3Dgitbook)

If you open a step counter to check one number, that number should come first. Today's steps sit at the top of the Measure tab in large digits. While the tab is open, new changes from the sensor appear without a refresh. A clip-on pedometer used to do this job; here the step sensor already in your phone does it.

Daily totals come from the phone's step sensors and the Recording API in Google Play services. So the app needs compatible step sensors and supported Google Play services. The step count can lag a little, depending on when the sensor and the provider update.

The status under the number explains an empty or short count. Without physical activity permission, a notice asks for it and offers a button to open app settings. If measurement stopped, the app asks you to restart it. On the first recording day, or on a day with a gap, the record is marked as partial. You can see why a count is missing without reinstalling the app to find out.

## Automatic daily measurement continues across midnight

With automatic daily measurement on, your daily steps add up without any extra taps. While it runs, the app records steps along with locations and speeds. At midnight it starts a new daily record. Starting or resuming measurement requests physical activity access and precise location. Background location permission is not requested.

Recording continues with a notification when you switch apps or turn the screen off. You control measurement inside the app, not from the notification. If the app process is terminated or the phone reboots, reopen the app and start measurement again.

Turning automatic recording off does not wipe anything. Before it stops, the app saves any available step history that has not been synced yet. Daily records you already saved remain. As a step tracker, it lets you pause recording without worrying about the days before.

## An interval saves one walk with its own name

[![An interval record named Evening walk by the Han River with steps, distance and route](https://droidactor.github.io/assets/shots/pedometer/en-US/06-interval.webp)](https://play.google.com/store/apps/details?id=com.droidactor.pedometer&hl=en&referrer=utm_source%3Dgitbook)

A daily total covers the whole day, so it cannot single out an evening walk around the park. An interval groups the steps and route from start to finish into one record with a name. Use it when you want a walking log for a regular walk or a commute on foot.

Here is how an interval works.

1. On the Measure tab, tap Start interval and allow the permission requests the first time.
2. Pause when you rest on a bench or stop at a shop, and resume when you start walking again.
3. Finish the interval to save it. If you started by mistake, discard it instead.
4. Find the record on the Records tab to check the route and step count, and rename it if needed.

Daily measurement and intervals run independently. Turning daily measurement off leaves an active interval running. Finishing or discarding an interval leaves daily measurement running. When both run, they share the same original samples. That is why steps from an interval are not added to your daily total twice.

## The Records tab replays the walking route on a map

[![Records tab with a 7-day bar chart of daily steps](https://droidactor.github.io/assets/shots/pedometer/en-US/02-history.webp)](https://play.google.com/store/apps/details?id=com.droidactor.pedometer&hl=en&referrer=utm_source%3Dgitbook)

The Records tab collects everything you saved. The Daily, Intervals and All filters narrow the list. The daily view shows the last 7 days as a bar chart, and the arrow moves to the previous week. Open a record and its route is drawn again on Google Maps, which needs a network connection.

[![Full-screen route map colored by speed, with speed, altitude and steps per minute below](https://droidactor.github.io/assets/shots/pedometer/en-US/04-route-map.webp)](https://play.google.com/store/apps/details?id=com.droidactor.pedometer&hl=en&referrer=utm_source%3Dgitbook)

Tap a point on the route or move the time slider to check that moment. You see the recorded location, time, speed and other available data. The route line changes color with your speed, and the map and charts open in a full-screen view. Speed, altitude and steps-per-minute charts cover the range where samples were collected. They show at a glance how much you slowed down on a hill.

Tap a day, and the route you walked appears on the map. Drag the slider, and speed, altitude and steps change with it. [Watch the app demo](https://www.youtube.com/watch?v=BB0U2RsBGM4)

You can rename records later and delete finished interval records. Deleting an interval keeps any original samples that a daily record still uses. This walk tracker keeps steps and routes together, and your daily total stays the same.

Dotori Pedometer is a walking app focused on daily steps and walks. For hiking trail maps, saved places or location sharing, [Dotori GPS Tracker](https://play.google.com/store/apps/details?id=com.droidactor.gps&hl=en&referrer=utm_source%3Dgitbook) fits better.

## Records stay on your phone, and there are limits to know

| Item | Details |
| --- | --- |
| Account | Not required |
| Storage | Step history and routes stay on your phone and are not uploaded to a developer server |
| Permissions | Physical activity and precise location, when you start or resume measurement |
| Network | Needed to show routes on Google Maps |
| Ads | One banner at the top of the screen |

Step history and routes are not added to advertising requests either. Showing ads and Google Maps still involves the data processing of those services. In Settings, choose a light or dark theme and the language: system, English or Korean. Screen orientation can follow the system or stay in portrait or landscape. Settings also opens help, an app update check and advertising privacy options.

Measurement has limits. The first day includes only the steps after measurement starts. The step count can also differ from your actual steps. Where location accuracy is low, parts of the route can be missing or the distance can be off. Removing permissions or battery saving can leave gaps. The app does not guarantee accuracy or uninterrupted recording.

The provider keeps step history for up to ten days. History that expires before the app saves it may not be available later. Open the app every few days and check that the Measure tab shows a normal status.

## Start with today's step count

Dotori Pedometer puts today's steps and the measurement status on its first screen. Daily measurement builds your step history, and intervals save individual walks with routes. Records stay on your phone, and the Records tab replays them with a map and charts.

After installing, turn on automatic daily measurement on the Measure tab. On your next walk, tap Start interval.
