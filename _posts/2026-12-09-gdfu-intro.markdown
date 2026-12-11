---
layout: post
date: 2026-12-09 12:00:00 +1200
title: "Introducing GDFU"
description: "An intro to long-range OTA updates via GDFU."
image: "assets/images/2026/12/09/gdfu-hero.webp"
author: kasvoton
categories:
  - Firmware
tags:
  - OTA
  - GFSK
---


*Updating hard-to-reach nRF52840-based MeshCore repeaters over a dedicated long-range radio link.*

As our MeshCore networks grow, our repeaters end up in harder places to reach. Mountain tops, rooftops, telecom towers and isolated solar-powered poles give great coverage. They're much less fun when a new firmware version comes out.

Bluetooth OTA updates already made life easier, and community projects like the [drone-based OTA updater](https://blog.meshcore.io/2026/06/22/drone-ota) went further. Both still need a Bluetooth device fairly close to the repeater.

So why rely on a tiny Bluetooth PCB antenna, often tucked inside the enclosure, when the repeater already has a sub-GHz radio wired to a good external antenna?

GDFU grew out of that question.

And it isn't only about range. It's about comfort too. If the repeater on your roof needs an update, you can now do it from the couch, with a beer in hand.

## Introducing GDFU

GDFU (GFSK Device Firmware Update) is an open-source project from the [MeshCore Portugal](https://meshcore.pt) community. It brings long-range wireless firmware updates to nRF52840-based devices.

The SX1262 radio in many MeshCore repeaters does more than LoRa. Instead of Bluetooth, GDFU uses this sub-GHz radio to receive the firmware with GFSK (Gaussian Frequency Shift Keying) modulation.

You don't need an internet connection or extra hardware inside the repeater, as long as its hardware is compatible. The firmware goes straight to the target repeater over a point-to-point radio link, without passing through the MeshCore network.

## Why GFSK?

LoRa already has great range, so why not send firmware over it?

LoRa is built to move small payloads over long distances, even in poor radio conditions. That suits mesh traffic, where a message is a few dozen to a few hundred bytes.

Firmware is different. A firmware image is hundreds of kilobytes, and sending it with typical MeshCore LoRa settings takes far longer and uses a lot of airtime.

GFSK trades some distance for speed. It can't match LoRa's range or receiver sensitivity. In this use, though, it reaches much further than Bluetooth and runs much faster than the LoRa settings MeshCore usually uses.

GDFU runs at 80 kbps. We don't need to update a repeater from tens of kilometres away. We only need to get close enough that nobody has to climb up to it.

GDFU also stays off the mesh channel. It runs on its own frequency, so a firmware transfer takes no airtime from MeshCore and adds no traffic to the mesh. With enough frequency separation, the rest of the network keeps working during a transfer. Only the repeater being updated goes offline while it's in DFU mode.

## Three pieces of the puzzle

GDFU has three separate components:

<img alt class="mx-auto" src="/assets/images/2026/12/09/three-components.jpeg"  />

### _GDFU bootloader_

The GDFU bootloader is based on Huw Duddy's (oltaco) [OTAFIX project](https://github.com/oltaco/Adafruit_nRF52_Bootloader_OTAFIX), which builds on the Adafruit nRF52 bootloader. GDFU adds firmware reception over the SX1262 radio.

In DFU mode, the repeater announces itself over the radio at regular intervals and waits for a GDFU proxy to start an update.

The bootloader doesn't depend on MeshCore, so it can still recover a repeater whose application firmware no longer works.

### _GDFU proxy_

Phones don't have a sub-GHz radio, so the proxy sits in between.

The proxy is an ESP32 board with an SX1262 or SX1276 radio. Your phone connects to it over Bluetooth Low Energy (BLE), and the proxy talks to the repeater.

The Heltec WiFi LoRa 32 V3 is a good place to start. It has everything the proxy needs, plus an OLED display that shows the progress of an update.

Got one sitting unused in a drawer? Now it has a job.

### _GDFU - application_

The GDFU application finds repeaters, configures the proxy, picks the firmware and shows the update's progress.

It runs on Android and iOS, so you don't need a laptop or terminal commands to update a repeater.

The full chain looks like this:

Phone → Bluetooth → GDFU proxy → GFSK radio → repeater

Bluetooth only has to reach from you to the proxy. The sub-GHz link covers the rest.

## What does this mean in practice?

With good antennas, favourable terrain and clear line of sight, a sub-GHz GFSK link can reach several kilometres. For remote sites, that saves a lot of trips.

- **Fewer site visits.** Update a repeater from a nearby road, car park or any spot you can get to.
- **No climbing, no opening enclosures.** The waterproof installation stays sealed.
- **Faster rollouts.** Keeping remote repeaters up to date takes far less time.
- **No extra mesh traffic.** Transfers happen off the MeshCore channel.
- **One proxy, many repeaters.** A single portable proxy covers every compatible repeater you maintain.
- **Remote recovery.** A failed update or broken application firmware doesn't automatically mean a site visit.
- **Reliable transfers.** CRC checks, acknowledgements, retransmissions and firmware validation catch transmission errors and recover from them.

Reaching a repeater through MeshCore doesn't mean you can reach it with GDFU. Terrain, antennas, transmit power and radio conditions all decide that.

## How to set up and use GDFU

This guide uses the Heltec T114 as the repeater and the Heltec WiFi LoRa 32 V3 as the proxy. We've tested both with GDFU on real hardware.

### _1. Prepare your repeater_

Before you install the repeater somewhere hard to reach, replace its bootloader with the GDFU bootloader.

1. Go to the [GDFU Bootloader repository](https://github.com/jbrazio/gdfu-bootloader).
2. Get the GFSK-enabled bootloader for your board and radio frequency.
3. Flash it over USB or SWD.
4. Install a compatible [MeshCore repeater firmware](https://github.com/meshcore-dev/MeshCore/commit/25f9f38e98f1a47522e3f58ef00f87fb6d0683d8) (merged on dev 25f9f38).
5. Check that the repeater can enter DFU mode.

You only do this once. After that, you can update the application firmware over the air.

Is your repeater already deployed with the OTAFIX bootloader? You can migrate it to GDFU from Bluetooth range by uploading the new bootloader as a BLE DFU update. You might still need to climb the tower to get within range, but at least you won't have to take the repeater down or open its enclosure.

The GFSK-enabled bootloader keeps USB DFU, so you can still recover the repeater with a cable if you need to.

### _2. Prepare your GDFU proxy_

1. Go to the [GDFU Proxy repository](https://github.com/jbrazio/gdfu-proxy).
2. Get the proxy firmware for your ESP32 board.
3. Connect the board to your computer over USB and flash the firmware as the project instructions describe.
4. Fit an antenna made for your operating frequency.
5. Power up the proxy.

Once running, the proxy advertises itself over Bluetooth as `GFSK DFU PROXY`.

Unplug it from your computer, connect it to a USB power bank and take it into the field.

### 3. Install the GDFU application

Get the app from:

- [Android, Google Play](https://play.google.com/store/apps/details?id=pt.meshcore.gdfu)
- [iOS, Apple App Store](https://apps.apple.com/app/gfsk-dfu-firmware-updater/id6837293282)

Open the app and connect to your proxy.

Make sure the radio profile matches the one configured in your repeater's bootloader. You can change the proxy's profile in the app. The repeater's profile is set when you build its bootloader.

Use hardware and antennas made for the frequency you pick, and follow your local radio regulations.

### _4. Update your repeater_

1. Find a spot you can get to with a good radio path to your repeater.
2. Power up your GDFU proxy.
3. Open the GDFU app and connect over Bluetooth.
4. Check the radio profile and transmit power.
5. Send the `start ota` command to your repeater through MeshCore remote administration.
6. Wait for the repeater to show up in the app's list of discovered devices.
7. Select the repeater you want to update.
8. Select the appropriate firmware package, which you can download directly from the app.
9. Start the update and watch its progress.
10. When the update finishes, wait for the repeater to restart.
11. Contact the repeater through MeshCore and check its firmware version.

That's it. You've updated the repeater without going up to it.

## A few things to keep in mind

Test the whole process on your workbench before you deploy a repeater somewhere hard to reach.

Not every nRF52840 board is compatible. Check the project's hardware compatibility list, and note which boards are hardware-tested and which are only build-tested.

## Built by the community, for the community

Building a mesh is only half the job. The other half is keeping it running and up to date as it grows.

GDFU came from testing what our existing hardware could do and sharing the results.

All three components are open source:

- [GDFU Application](https://github.com/jbrazio/gdfu) (MIT)
- [GDFU Proxy](https://github.com/jbrazio/gdfu-proxy) (GPL-3.0)
- [GDFU Bootloader](https://github.com/jbrazio/gdfu-bootloader) (MIT)

There's more on the [MeshCore Portugal project page](https://www.meshcore.pt/en/projects/gdfu).

If you try GDFU, tell us how it went. We especially want to hear what distances you reached, which antennas you used and any new hardware you got working.

Next time a MeshCore release comes out, maybe the ladder can stay at home.