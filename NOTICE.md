# Notices

## CaseControl

Copyright (C) 2026 Maximilian Kielholz

CaseControl is free software: you can redistribute it and/or modify it under the terms of the GNU General Public
License as published by the Free Software Foundation, either version 2 of the License, or (at your option) any later
version (`GPL-2.0-or-later`). It is distributed WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See `LICENSE` for the full text of the GNU General Public
License, version 2.

## OpenRGB

The device drivers are modified ports of OpenRGB, Copyright (C) Adam Honse and contributors,
https://gitlab.com/CalcProgrammer1/OpenRGB, licensed under GPL-2.0-or-later. The ported code was rewritten in Rust;
protocol constants, packet layouts, board tables and LED layouts were taken from the OpenRGB sources (upstream commit
`4f2d8920d8e187e8e47b36ebe3c12301e23eda37`, a reference copy is in `reference/openrgb/`). Each ported file starts with
a line naming OpenRGB as its origin.

| CaseControl file(s) (modified ports) | OpenRGB source |
| --- | --- |
| `crates/cc-drivers/src/msi_mystic_light/{mod,controller,protocol,boards}.rs` | `Controllers/MSIMotherboardController/` (`MSIMotherboardControllerDetect.cpp`, `MSIMotherboard185Controller/*`, `MSIMotherboardCommon.h`) |
| `crates/cc-drivers/src/wooting/{mod,controller,protocol,layout}.rs` | `Controllers/WootingKeyboardController/` (`WootingKeyboardController*`, `WootingV3KeyboardController/*`, `RGBController_WootingKeyboard.*`) |
| `crates/cc-drivers/src/logitech/{mod,hidpp,lightspeed,g560}.rs` | `Controllers/LogitechController/` (`LogitechControllerDetect.cpp`, `LogitechProtocolCommon.*`, `LogitechHIDPP20Controller/*`, `LogitechLightspeedController/*`) |
| `crates/cc-drivers/src/nvidia_illumination/{mod,controller,table,mapping}.rs` | `Controllers/NVIDIAIlluminationController/` (`NVIDIAIlluminationV1Controller_*`, `RGBController_NVIDIAIllumination_*`, `NVIDIAIlluminationControllerDetect_*`, `nvapi_accessor_*`), `pci_ids/pci_ids.h` |
| `crates/cc-nvapi/src/{raw,model,win}.rs` | `dependencies/NVFC/nvapi.h`, `nvapi.cpp` (NvAPI illumination ABI as used by OpenRGB) |

The device model in `crates/cc-core` follows the semantics of OpenRGB's `RGBController` (zones, LEDs, modes) without
copying its code.

## Lucide

The icons in the app are [Lucide](https://lucide.dev) icons, from the npm package `@lucide/vue`. Its licence file:

> ISC License
>
> Copyright (c) 2026 Lucide Icons and Contributors
>
> Permission to use, copy, modify, and/or distribute this software for any
> purpose with or without fee is hereby granted, provided that the above
> copyright notice and this permission notice appear in all copies.
>
> THE SOFTWARE IS PROVIDED "AS IS" AND THE AUTHOR DISCLAIMS ALL WARRANTIES
> WITH REGARD TO THIS SOFTWARE INCLUDING ALL IMPLIED WARRANTIES OF
> MERCHANTABILITY AND FITNESS. IN NO EVENT SHALL THE AUTHOR BE LIABLE FOR
> ANY SPECIAL, DIRECT, INDIRECT, OR CONSEQUENTIAL DAMAGES OR ANY DAMAGES
> WHATSOEVER RESULTING FROM LOSS OF USE, DATA OR PROFITS, WHETHER IN AN
> ACTION OF CONTRACT, NEGLIGENCE OR OTHER TORTIOUS ACTION, ARISING OUT OF
> OR IN CONNECTION WITH THE USE OR PERFORMANCE OF THIS SOFTWARE.
>
> ---
>
> The following Lucide icons are derived from the Feather project:
>
> airplay, alert-circle, alert-octagon, alert-triangle, aperture, arrow-down-circle, arrow-down-left, arrow-down-right, arrow-down, arrow-left-circle, arrow-left, arrow-right-circle, arrow-right, arrow-up-circle, arrow-up-left, arrow-up-right, arrow-up, at-sign, calendar, cast, check, chevron-down, chevron-left, chevron-right, chevron-up, chevrons-down, chevrons-left, chevrons-right, chevrons-up, circle, clipboard, clock, code, columns, command, compass, corner-down-left, corner-down-right, corner-left-down, corner-left-up, corner-right-down, corner-right-up, corner-up-left, corner-up-right, crosshair, database, divide-circle, divide-square, dollar-sign, download, external-link, feather, frown, hash, headphones, help-circle, info, italic, key, layout, life-buoy, link-2, link, loader, lock, log-in, log-out, maximize, meh, minimize, minimize-2, minus-circle, minus-square, minus, monitor, moon, more-horizontal, more-vertical, move, music, navigation-2, navigation, octagon, pause-circle, percent, plus-circle, plus-square, plus, power, radio, rss, search, server, share, shopping-bag, sidebar, smartphone, smile, square, table-2, tablet, target, terminal, trash-2, trash, triangle, tv, type, upload, x-circle, x-octagon, x-square, x, zoom-in, zoom-out
>
> The MIT License (MIT) (for the icons listed above)
>
> Copyright (c) 2013-present Cole Bemis
>
> Permission is hereby granted, free of charge, to any person obtaining a copy
> of this software and associated documentation files (the "Software"), to deal
> in the Software without restriction, including without limitation the rights
> to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
> copies of the Software, and to permit persons to whom the Software is
> furnished to do so, subject to the following conditions:
>
> The above copyright notice and this permission notice shall be included in all
> copies or substantial portions of the Software.
>
> THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
> IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
> FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
> AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
> LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
> OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
> SOFTWARE.

Third-party Rust crates and npm packages keep their own licences; `deny.toml` lists the allowed ones.
