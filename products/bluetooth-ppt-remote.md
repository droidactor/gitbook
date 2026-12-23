---
description: "The five keyboard actions a presentation remote actually needs, how a phone sends them over standard Bluetooth HID with nothing installed on the PC, and the one-way limitation to plan around."
---

# Present With Your Phone, Not a Clicker

[![Google Play QR + Dotori Bluetooth PPT Remote](https://droidactor.github.io/assets/banner/en/bt-ppt-qr-gitbook.png)](https://play.google.com/store/apps/details?id=com.droidactor.bt_ppt&referrer=utm_source%3Dgitbook)

[https://play.google.com/store/apps/details?id=com.droidactor.bt_ppt](https://play.google.com/store/apps/details?id=com.droidactor.bt_ppt&referrer=utm_source%3Dgitbook)

The clicker is in the bag you left at the office, and your talk starts in ten minutes.

A presentation remote is a small keyboard in disguise. It sends a handful of keys and keeps the Bluetooth session alive. [Dotori Bluetooth PPT Remote](https://play.google.com/store/apps/details?id=com.droidactor.bt_ppt&hl=en&referrer=utm_source%3Dgitbook) does that from the phone already in your pocket. This post covers the five keys it sends and what pairing looks like. It ends with the limitation to plan around.

[Watch the English demonstration](https://www.youtube.com/watch?v=9dWLi2gA8yE) to see the remote control a slideshow first.

## Five actions, and nothing else to send

There is no text entry here and no pointer. The whole app sends five things.

| Remote action | Keys sent | What PowerPoint does |
| --- | --- | --- |
| Previous | `PageUp` | Moves to the previous slide |
| Next | `PageDown` | Moves to the next slide |
| From beginning | `F5`, then `Home` | Opens the slideshow and forces slide one |
| From current | `Shift+F5` | Starts from the selected slide |
| End | `Escape` | Leaves the slideshow |

[![The presenter screen with large Previous and Next areas and the start and end actions separated above](https://droidactor.github.io/assets/shots/bt-ppt/en-US/01-presenter-control.webp)](https://play.google.com/store/apps/details?id=com.droidactor.bt_ppt&hl=en&referrer=utm_source%3Dgitbook)

Most of the screen is Previous and Next. Those are the two you press without looking down, so they get the area. Start and end sit apart, above those two areas. Touching either one mid-talk cuts the slideshow.

The pause between `F5` and `Home` is deliberate. PowerPoint needs a moment to create the slideshow window. Send both with no gap and `Home` can land in the editing window instead.

If you also need to type a search term or move a pointer, that is a different job. [Dotori Bluetooth Keyboard](https://play.google.com/store/apps/details?id=com.droidactor.bt_keyboard&hl=en&referrer=utm_source%3Dgitbook) gives you a trackpad and a full layout. This app leaves both out on purpose. During a talk they are mostly things to hit by mistake.

## The presentation PC installs nothing

The phone runs the Bluetooth HID Device profile, the same one a real wireless keyboard uses. The PC sees an ordinary keyboard. No driver, no companion program, no account, and no USB dongle to lose.

1. Turn Bluetooth on at both ends and grant the permissions the app asks for.
2. Open the PC's Bluetooth settings.
3. Press **Start connection** in the app and make the phone discoverable.
4. Pick the phone on the PC and confirm the pairing request on both screens.
5. Wait for HID registration and the minimum report check to finish.

[![Settings showing the connected PC, host switching, reconnect on startup, and language](https://droidactor.github.io/assets/shots/bt-ppt/en-US/03-settings.webp)](https://play.google.com/store/apps/details?id=com.droidactor.bt_ppt&hl=en&referrer=utm_source%3Dgitbook)

Connection and host settings live outside the presenter view. Turn on reconnect at startup and the next session is just opening the app. The interface follows the system language, or you pick English or Korean yourself.

Requirements are short. Android 9.0 or newer, on a phone that has the Bluetooth HID Device profile. On the other end, any PC that accepts a standard Bluetooth keyboard.

## The banner sits at the top and stays there

The app is free and carries a banner ad. One banner is pinned at the top of every screen, the presenter view included. Moving between screens does not rebuild it.

What matters is that it never moves the controls. The slot keeps its height even before an ad loads, or when you decline consent. If a late-loading ad pushed the buttons down, the thumb aiming for Next would hit End.

There are no full-screen ads.

## It is one-way, so read the screen behind you

The app sends keys. It cannot read the PC back. The phone will not show the current slide number. It cannot confirm that PowerPoint received anything either. A remote that displayed that state would be inventing it.

[![The help screen listing the exact keys, the requirements, and the one-way limitation](https://droidactor.github.io/assets/shots/bt-ppt/en-US/04-help-about.webp)](https://play.google.com/store/apps/details?id=com.droidactor.bt_ppt&hl=en&referrer=utm_source%3Dgitbook)

So when a press seems to do nothing, check the room rather than the phone.

- **The wrong window has focus.** Keys go to whatever application is active on the PC.
- **The PC was asleep.** The first key may wake it without advancing anything.
- **The app is not PowerPoint.** Previous, Next and End travel well, but the start shortcuts above are PowerPoint behavior.
- **Power saving closed the session.** Reopen the remote and reconnect before continuing.

## Wrap-up

A phone already carries the radio a clicker has. Five keys cover a talk, and the receiving PC installs nothing. The trade is that nothing comes back, so the projected slide is your only status display.

Press all five against a real file before the room fills. From beginning and End are the two that behave differently from one presentation app to the next.
