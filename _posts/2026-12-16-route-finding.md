---
layout: post
date: 2026-12-16 12:00:00 +1200
title: "How does MeshCore find new routes"
description: "How Does MeshCore Find a New Route When a Repeater Goes Offline?"
image: "assets/images/2026/12/16/image%202.png"
author: seeedstudio
categories:
  - Guides
tags:
  - Routes
---

[MeshCore](https://meshcore.io/) uses LoRa radios to exchange messages without an Internet connection\. A **companion** is the radio you use to send and receive messages\. A **repeater** extends coverage by relaying packets between radios beyond each other’s direct range\.

Suppose you use a [MeshTracker X1](https://www.seeedstudio.com/SenseCAP-MeshTracker-X1-for-Meshcore-p-7047.html) to message a contact beyond direct range\. Two repeaters, A and B, can reach both of you\. Your last direct message reached your contact through A, and your X1 saved that route\. If A goes offline, how does MeshCore find its way through B? This article will help you further understand MeshCore’s information strategy by explaining how this is implemented\.

## What Does the X1 Remember About a Contact?

A MeshCore companion device, like X1, will store **contacts' public key** and **outgoing  path**\. Contact’s **public key** lets the radios establish a shared secret for encrypted messages\.  The two radios can exchange public keys through signed announcements called [adverts](https://github.com/meshcore-dev/MeshCore/blob/main/docs/faq.md#24-q-what-is-an-advert-in-meshcore)\. A zero\-hop advert reaches nearby radios directly\. A flood advert can travel farther through repeaters\. The **outgoing path** tells the X1 which repeaters to use\. If A disappears, only the path needs updating\.

<img alt class="mx-auto" src="/assets/images/2026/12/16/image.png" />

An advert arriving through A will tell how that announcement reached you\. Your next DM travels in the opposite direction and uses your own outgoing path\. Once both radios have saved each other’s contact details, they can discover a new path without exchanging adverts again\.

<img alt class="mx-auto" src="/assets/images/2026/12/16/image%202.png" />

## When Can Repeater B Forward the Message?

With a **saved path**, the packet carries a list of repeaters to use, in order\. Each matching repeater removes its entry and forwards the packet\. If A is the only entry, B can hear the transmission but has no instruction to relay it\. Repeating that same attempt still leaves B out\.

With a **flood**, the path starts empty\. Each eligible repeater adds its identifier as it forwards the packet\. A copy arriving through B now carries a record of that hop\. The receiver can use that record to tell the sender which way the message travelled\.

Public and private channels also use flooding\. A flooded DM stays encrypted for one recipient, so B can relay it without reading the text\.

## How Does the X1 Learn a New Path After A Goes Offline?

When A falls down, the next DM still follows the saved path through A\. When the app times out waiting for a delivery acknowledgement, it knows only that delivery is unconfirmed\. The message may have been lost on the way out, or the reply may have been lost on the way back.

<img alt class="mx-auto" src="/assets/images/2026/12/16/image%201.png" />

**1\. The app retries the message\.** A retry through A can succeed if the interruption was brief\. If direct attempts run out and flood retries are enabled, the app can send the encrypted DM itself as a flood\. The number of attempts depends on the app version and message settings\. The X1 can now reach the recipient through any eligible path, including B\.

**2\. The recipient reports the path that worked\.** B appends its identifier and forwards the DM\. The recipient copies the recorded path into a delivery report, includes the ACK and sends that report back as a separate flood\. Even if another repeater carries the report back, it still describes the original journey from the X1 through B to the recipient\. That distinction matters when a link works better in one direction than the other\.

**3\. The X1 saves B for the next DM\.** The chat firmware copies the reported path into the contact’s outgoing\-path field and checks the ACK against the pending message\. The ACK confirms receipt by the remote radio\. The path tells the X1 where to send the next DM\. If the report is lost, the recipient may already see the text while the sender has neither confirmation nor the new route\.

**What should I do if my DM stays unconfirmed?**

1\. Let the current retries finish\. Check the app’s message settings to see whether it allows flood attempts\. Sending several copies while retries are running adds traffic and makes the results harder to interpret\.

2\. If the contact still shows the old route through A, use **Reset Path** for that contact\. This marks the outgoing path as unknown and keeps the public key\. Send one short test DM and wait for its ACK\.

3\. If the test succeeds, check the contact’s outgoing path again\. A newly saved path through B shows how the test reached the recipient\. Send a second DM normally to check whether the X1 can reuse that path\.

4\. If the flood also fails, check that the other radio is on and within reach of the mesh\. If you can check B’s configuration, look at its flood scope and hop limits\. A repeater can hear a packet and still decline to forward it\.

**My contact received the DM\. Why does my app still show it as unconfirmed?**

Ask your contact to reply with the time or a few words from the message\. If they can identify it, the outward trip succeeded\. A missing ACK then points to the return report or its processing\. A successful reply gives you a fresh example of traffic in the reverse direction, even if the earlier report was lost\.

**Should I set B manually if I can hear its adverts?**

Hearing B establishes that its signal reaches you\. The other half of the route is still untested\. If you know B can reach both radios, try it as a manual path and check for an ACK\. Otherwise, a flood lets the network reveal a working path\. If A was the only link, communication can resume when A returns, another route becomes available or the two companions move within direct range\.


