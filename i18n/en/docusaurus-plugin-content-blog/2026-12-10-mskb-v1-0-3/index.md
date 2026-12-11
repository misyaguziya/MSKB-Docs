---
title: MSKB v1.0.3
description: A steadier pointer, an adjustable key activation depth, ▲ and ▼ moving between lines in multi-line drafts, and automatic detection of VRChat's OSC port.
slug: mskb-v1-0-3
date: 2026-12-10
---

**MSKB v1.0.3** is out. The pointer is steadier when you aim at keys, and you can choose how far you pull the trigger to press a key. MSKB also finds VRChat's OSC port by itself.

<!-- truncate -->

<video controls playsInline preload="metadata" width="960" height="540" style={{maxWidth: '100%', height: 'auto'}} aria-label="Pointer stability, trigger depth, multiline navigation, and OSC port detection in MSKB v1.0.3" src="/MSKB-Docs/media/mskb-v1.0.3-update.mp4" />

## Improvements

### A steadier pointer

The pointer is steadier when you aim at keys in VR. If you're lying down and looking at the ceiling, you can now bring the keyboard back into view.

### Key activation depth can be adjusted

"VR controls" has a new "Key activation depth" setting. Choose "Customize" and use the slider to set how far you pull the trigger to press a key. You can adjust it in VR or on the desktop. Both change the same setting.

See [Key activation depth](/customize#key-activation-depth) for details.

### ▲ and ▼ move between lines in multi-line drafts

When a draft contains line breaks, ▲ and ▼ move the cursor up or down a line. Their spoken labels change to "Line above" and "Line below." In a single-line draft, the same keys still step through sent messages.

See [Moving between lines](/input/editing#move-between-lines) for details.

### VRChat's OSC port is found automatically

MSKB now finds VRChat's OSC port automatically on the same PC. It is switched with "Detect with OSCQuery" under "OSC" in the settings window, and is on by default. If VRChat doesn't respond, MSKB stops waiting sooner. If it can't find VRChat or finds multiple copies running, it uses the port in your settings.

See [OSC in the PC settings window](/settings/pc#osc) for details.

## Fixes

- Fixed a VR window appearing on the desktop after a change to your monitor layout.

## Download

- [Download (BOOTH)](https://misyaguziya.booth.pm/items/9093442)
- [Bugs and requests (GitHub Issues)](https://github.com/misyaguziya/MSKB-Docs/issues)
