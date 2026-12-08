---
title: "Lumi — Shared Reels"
description: "A Chrome extension for opening and navigating shared Instagram reels from a conversation."
summary: "Continue through identifiable incoming reels in the native player, starting from the reel shared with you."
ShowBreadCrumbs: true
ShowToc: true
ShowReadingTime: false
sourceUrl: "https://github.com/Yousif-Sahito/Lumi-instagram-Extension"
techStack: "JavaScript · Chrome Extensions · Manifest V3"
---

## Overview

Lumi observes a user's click on a shared Instagram reel and helps navigate identifiable incoming reels in the same conversation using Instagram's native player. It starts at the selected card; scrolling over the video or using arrow keys moves through the available queue.

## Design and privacy

- The extension uses the current tab and native Instagram player.
- Queue data and a recent sanitized execution trace stay in Chrome session storage.
- The README says Lumi makes no independent network calls.
- When a card cannot be identified safely, the session returns to the conversation.

## Compatibility status

Native sign-in, playback restrictions, and autoplay rules still apply. The README says an authenticated scrolling retest remains before version 1.0.0.
