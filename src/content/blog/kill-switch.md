---
title: 'KILLSWITCH: the most destructive cyber attacks, and what connects them'
description: 'A sourced dataset of 85 major cyber attacks from 1988 to 2026, drawn as a network: attacks linked by the actors behind them, the tools and exploits they reused, and documented relations like "enabled by". Plus a hit map of who attacked whom and step-by-step attack chains.'
pubDate: 'Dec 02 2026'
heroImage: '/kill-switch-hero.webp'
liveUrl: 'https://kill-switch.pages.dev/'
---

[**Open KILLSWITCH →**](https://kill-switch.pages.dev/) · [Source on GitHub](https://github.com/dommyrock/kill-switch)

KILLSWITCH maps 85 of the most consequential cyber attacks, from the Morris worm in 1988 to 2026, and shows how they connect.

## The idea

Big cyber attacks are rarely one-offs. The same military units come back year after year, leaked exploits get reused, and one attack makes the next one possible. EternalBlue, an NSA exploit leaked by the Shadow Brokers in April 2017, powered WannaCry in May and NotPetya in June. The same GRU unit, Sandworm, sits behind the Ukrainian grid blackouts, NotPetya and Olympic Destroyer. A list hides that, so the site draws the attacks as a network.

It started as *not-not-petya*, named after NotPetya: a wiper disguised as ransomware, widely called the costliest cyberattack on record. The visual style comes from the thumbnail of a video about Moonlight Maze, one of the first state hacking campaigns: CRT red on black, dashed lines and pixel type.

## What the connections mean

- **Each node is an attack.** Its size is a severity score from 0 to 100, built from six ratings: economic, physical, scale, societal, strategic and novelty. The score sets the tier: S (catastrophic), A, B or C.
- **Solid red line: a documented relation** between two attacks, such as *enabled by*, *successor*, *code lineage* or *same campaign*. WannaCry is "enabled by" the Shadow Brokers leak.
- **Darker red line: the same actor**, for example two attacks both attributed to Sandworm or to North Korea's Lazarus.
- **Dotted grey line: a shared tool or exploit**, such as EternalBlue or the same wiper. Generic admin tools like PsExec or Mimikatz count for less, so they don't tie everything together.
- **Only the strongest links are drawn.** Each attack keeps its three strongest connections plus every documented relation: 111 lines for 85 attacks.
- **Layout.** S- and A-tier attacks act as hubs near the centre, and every other attack clusters around the hub it is most connected to. Clicking an attack pulls its neighbours into a ring, with the reason for each link and the full dossier beside it.

## Also on the site

- **Index:** the four tiers, and a grid of which system layer each kind of attack hits (people, identity, endpoints, firmware, industrial controllers…).
- **Hit map:** every country as one tile. Click one to see who attacked it and whom it attacked. Of the 85 attacks, 51 had a primary target in an advanced economy and 29 in an emerging or developing one.
- **Attack chains:** a step-by-step breakdown with exploits, CVEs, ATT&CK techniques and what amplified the damage, drawn as a path through the system stack. It covers 27 of the 85 attacks so far (NotPetya has 16 stages, Stuxnet 14); the rest are in progress.

## How it's built

Each attack is a JSON file checked against a shared schema, with at least three sources such as government advisories, indictments and vendor reports. Gaps and disputed figures are recorded rather than smoothed over. The site is static [Astro](https://astro.build) with plain JavaScript and [d3-force](https://d3js.org/d3-force) for the network. The background is a WebGL fibre effect from React Bits, ported to vanilla JS. It is hosted on Cloudflare Pages.
