---
description: "How an Android phone registers itself as a standard Bluetooth HID mouse, what the trackpad and the two scroll rails send, and the one-way limit behind most confusing moments."
---

# Your Phone Is Already a Bluetooth Mouse

[![Google Play QR + Dotori Bluetooth Mouse](https://droidactor.github.io/assets/banner/en/bt-mouse-qr-gitbook.png)](https://play.google.com/store/apps/details?id=com.droidactor.bt_mouse2&referrer=utm_source%3Dgitbook)

[https://play.google.com/store/apps/details?id=com.droidactor.bt_mouse2](https://play.google.com/store/apps/details?id=com.droidactor.bt_mouse2&referrer=utm_source%3Dgitbook)

A mouse is a radio and a few numbers. It reports how far the pointer moved, which buttons are down, and how far the wheel turned. Nothing in that list requires a separate object on the desk.

[Dotori Bluetooth Mouse](https://play.google.com/store/apps/details?id=com.droidactor.bt_mouse2&hl=en&referrer=utm_source%3Dgitbook) makes an Android phone send those same reports. The computer sees an ordinary Bluetooth mouse. Below: what the surface sends, how the pairing is shared, and where a one-way link stops helping. [Watch the English demonstration](https://www.youtube.com/watch?v=337RV1qWbBk) to see the phone work as a mouse first.

## The computer installs nothing

The phone runs the Bluetooth HID Device profile. That is the profile a real wireless mouse uses. No driver, no companion program, no account, no server operated by anyone. You pair in the computer's own Bluetooth settings, exactly as you would for hardware.

[![The home screen, with connection state and the way into the trackpad](https://droidactor.github.io/assets/shots/bt-mouse/en-US/01-home.webp)](https://play.google.com/store/apps/details?id=com.droidactor.bt_mouse2&hl=en&referrer=utm_source%3Dgitbook)

Connecting is shown as four stages, not one spinner. They are HID registration, pairing, connection, and input readiness. Each fails for its own reason. A single "connecting…" would hide which one you are stuck on.

Requirements are short. Android 9.0 or newer, because the `BluetoothHidDevice` profile [arrived in API level 28](https://developer.android.com/sdk/api_diff/28/changes/pkg_android.bluetooth). On the other end, any computer that accepts a standard Bluetooth mouse.

## The surface, and the two rails beside it

Most of the screen is trackpad. Drag to move the pointer, tap to click, double-tap to double-click. Dedicated left, middle, and right buttons sit below it. A middle click is not something you want to find by accident.

[![The trackpad with its three buttons and the scroll rails along the top and side](https://droidactor.github.io/assets/shots/bt-mouse/en-US/06-mouse-control.webp)](https://play.google.com/store/apps/details?id=com.droidactor.bt_mouse2&hl=en&referrer=utm_source%3Dgitbook)

Scrolling gets its own strips, so it never competes with pointer movement.

- **The side rail** scrolls vertically. Tap it to step, drag it to run.
- **The top rail** scrolls horizontally, which wide spreadsheets and timelines need.

Pointer sensitivity has low, normal, and high. That setting matters more here than on hardware. Your thumb's reach is fixed by the screen, not by the size of the desk.

[![Settings: sensitivity, reconnection, and the list of computers used before](https://droidactor.github.io/assets/shots/bt-mouse/en-US/02-settings.webp)](https://play.google.com/store/apps/details?id=com.droidactor.bt_mouse2&hl=en&referrer=utm_source%3Dgitbook)

Turn on automatic reconnection and the last verified computer comes back when you open the app. Earlier computers stay in a list. Switching between a desktop and a laptop is one tap, not another trip through Bluetooth settings.

## One pairing, several apps

Say you already paired this phone with [Dotori Bluetooth Keyboard](https://play.google.com/store/apps/details?id=com.droidactor.bt_keyboard&hl=en&referrer=utm_source%3Dgitbook) or [Dotori Bluetooth PPT Remote](https://play.google.com/store/apps/details?id=com.droidactor.bt_ppt&hl=en&referrer=utm_source%3Dgitbook). This app reuses that session rather than demanding its own.

That is deliberate. Each app introduces the phone with a compatible HID descriptor. So you can move from typing to pointing to [sending numbers](https://play.google.com/store/apps/details?id=com.droidactor.bt_numpad&hl=en&referrer=utm_source%3Dgitbook). The host never re-pairs with what it would otherwise call a new device.

Pointer movement travels over Bluetooth to the computer you selected. It does not reach the developer. There is no login and no backend to reach.

## Where a one-way link stops

Bluetooth HID reports travel in one direction only. The phone says what moved. The computer never says where the pointer ended up. Several puzzling moments come from that one fact.

- **The app cannot show the pointer position.** Watch the screen you are controlling.
- **The first input may only wake a sleeping computer.** Move once, then move again for real.
- **Horizontal scrolling depends on the active program.** The report is standard; acting on it is not.
- **Aggressive power saving can drop a background connection.** Reopen the app and reconnect.

[![The help screen: requirements, gestures, and the one-way limitation](https://droidactor.github.io/assets/shots/bt-mouse/en-US/03-help.webp)](https://play.google.com/store/apps/details?id=com.droidactor.bt_mouse2&hl=en&referrer=utm_source%3Dgitbook)

The app is free and shows one banner at the top. The slot keeps its height before an ad loads, and when consent is declined. A late arrival never shifts the trackpad under your thumb. There are no full-screen ads.

## Wrap-up

A mouse is mostly a radio, and the radio is already in your pocket. Pair once in the computer's Bluetooth settings. The trackpad, the three buttons, and the two rails then behave like hardware. The honest caveat: nothing comes back the other way.

Try it before buying a travel mouse for the laptop bag. Pair it at your desk first, where a failed connection costs you nothing.
