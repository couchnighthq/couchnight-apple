# Branding assets carrying Silo branding (CouchNight fork)

> **2026-12-21, owner's Figma slot exports:** every image slot below now holds the owner's
> per-slot Figma export (couchnight-brand `art/figma/slots/`), used as-is, uniformly downscaled,
> or converted without a visual change. Where a row below describes the earlier generated art,
> this note overrides it: AppIcon + all macOS sizes = App icon export (square, full bleed);
> tvOS layers and Top Shelf = the tvOS exports (front @2x = App Store front downscaled);
> `SiloWordmark` = `silo-wordmark.png`, the 764×400 phone app logo export (replaces the SVG);
> `SiloMark` = adaptive foreground export at 77/154/231 px (square, the mark is smaller in its
> box than the old tight crop); `SiloProjectIcon` / `assets/icon.png` = App icon downscaled.

Branding pass (2026-11-27) replaced the shipped Silo artwork with CouchNight artwork from
`~/couchnight/brand/generated` (status column below: DONE / PENDING / KEPT).
Refreshed 2026-12-21 with the "Projectionist head" mark (camera body, amber-ringed lens) and the
one-colour cream wordmark from couchnight-brand `dist/assets` (same file names and pixel sizes; the
`SiloMark` PNGs keep their 79×77 / 159×154 / 238×231 boxes with the wider mark fitted inside). Asset *names* (e.g. `SiloWordmark`) are referenced
from Swift and stay unchanged; only the image contents should be swapped.

## App icons
| Path | What it is | Status |
|---|---|---|
| `iosApp/iosApp/Assets.xcassets/AppIcon.appiconset/AppIcon.png` | iOS/iPadOS single-size app icon (1024 px) | DONE — `apple/AppIcon-1024.png`, RGB, no alpha. No dark/tinted appearances in this set. |
| `iosApp/iosApp/Assets.xcassets/AppIcon.appiconset/AppIcon-mac-*.png` (10 files, 16–512 @1x/@2x) | macOS app icon sizes | DONE — resized from `apple/macOS-AppIcon-1024.png` (rounded + shadow, RGBA) |
| `iosApp/iosApp/Assets.xcassets/TVAppIcon.brandassets/App Icon.imagestack/Layer0…/Content(.png, @2x.png)` | tvOS Home Screen icon, back layer (parallax) | DONE — `tvOS-AppIcon/back-@1x/@2x` (400×240 / 800×480, opaque) |
| `iosApp/iosApp/Assets.xcassets/TVAppIcon.brandassets/App Icon.imagestack/Layer1…/Content(.png, @2x.png)` | tvOS Home Screen icon, front layer | DONE — `tvOS-AppIcon/front-@1x/@2x` (RGBA) |
| `iosApp/iosApp/Assets.xcassets/TVAppIcon.brandassets/App Icon - App Store.imagestack/Layer0…, Layer1…/Content.png` | tvOS App Store icon layers (1280×768) | DONE — `back-AppStore` / `front-AppStore` |

## tvOS Top Shelf
| Path | What it is | Status |
|---|---|---|
| `iosApp/iosApp/Assets.xcassets/TVAppIcon.brandassets/Top Shelf Image.imageset/Content(.png, @2x.png)` | Static Top Shelf image (referenced by `TVTopShelfPrimaryImage` in `iosApp/iosApp/tvOS-Info.plist`) | DONE — `TopShelf.png` / `@2x` (1920×720 / 3840×1440) |
| `iosApp/iosApp/Assets.xcassets/TVAppIcon.brandassets/Top Shelf Image Wide.imageset/Content(.png, @2x.png)` | Wide Top Shelf image (`TVTopShelfPrimaryImageWide`) | DONE — `TopShelfWide.png` / `@2x` (2320×720 / 4640×1440) |

## In-app logos
| Path | What it is | Status |
|---|---|---|
| `iosApp/iosApp/Assets.xcassets/SiloWordmark.imageset/silo-wordmark-white.svg` | "Silo" wordmark; shown via `SiloWordmarkView` on server setup, profile selection, Home header, Mac sidebar, tvOS top menu bar, Marquee layout | DONE — one-colour cream `common/wordmark.svg` paths (two-tone until 2026-12-21) centred on the same 764×400 canvas (layout height unchanged; the longer word fills the width) |
| `iosApp/iosApp/Assets.xcassets/SiloMark.imageset/silo-mark-flat.svg` | Silo mark (glyph); used in `DesignSystem/Marquee/MarqueeTV.swift` | DONE as PNG — no vector CouchNight mark exists, so the SVG became `silo-mark-flat.png`/`@2x`/`@3x` (79×77 / 159×154 / 238×231) from `common/mark-cutout.png`; `siloIconField` behind it set to indigo `#1D1238` |
| `iosApp/iosApp/Assets.xcassets/SiloProjectIcon.imageset/silo-project-icon-{128,256,512}.png` | Silo project icon; used in `DesignSystem/Marquee/MarqueeControls.swift` | DONE — from `common/icon-master-1024.png`, same 128/256/512 sizes |

## Launch screens and brand colours
| Path | What it is | Status |
|---|---|---|
| `iosApp/iosApp/Assets.xcassets/LaunchBackground.colorset` | iOS launch screen colour (`UILaunchScreen.UIColorName` in `iosApp/iosApp/Info.plist`); tvOS uses an empty `UILaunchScreen` | KEPT black — no launch-image slot exists (`apple/LaunchScreen-1170x2532.png` unused); change together with `SiloBackground` in the theme pass to avoid a colour jump |
| `iosApp/iosApp/Assets.xcassets/AccentColor.colorset` | App accent/tint colour | PENDING — theme pass |
| `iosApp/iosApp/Assets.xcassets/Colors/Silo{Primary,Background,Surface,SurfaceVariant,SecondaryText,Success,Error}.colorset` | Silo brand palette used across the UI | PENDING — theme pass (also `Theme/Colors.swift` `siloBrandBlue`/`siloBrandRed` used by `DefaultArtwork.swift`) |

## Repository / store imagery (not shipped in the app)
| Path | What it is | Status |
|---|---|---|
| `assets/icon.png` | Repository icon | DONE — icon master at 256×256 |
| `project-images/app-store/iphone/*.jpg`, `project-images/app-store/apple-tv/*.jpg` | App Store screenshots used in README (show Silo UI/wordmark) | PENDING — need new screenshots from a built app |
| `project-images/silo-apple-native/`, `silo-companion/`, `silo-tvos/`, `silo-web/` + `*-contact-sheet.png` | Silo-branded screenshot sets | PENDING — need new screenshots |
| `docs/images/**`, `docs/mockups/**`, `docs/tvos-redesign-mockups/shots/**` | Design docs/mockups with Silo UI | PENDING (docs only, not shipped) |

## Not image assets but brand-bearing (for the owner's checklist)
- `iosApp/iosApp/Localizable.xcstrings`, `iosApp/InfoPlist/*/InfoPlist.xcstrings`: product name in UI copy; generated from silo-translations (see CHANGES-FROM-UPSTREAM.md).
- `iosApp/iosApp/Screens/Settings/SiloLegalLinks.swift`: privacy policy (`siloserver.org/privacy`) and source-code links (`github.com/Silo-Server/silo-apple`).
- `iosApp/iosApp/Screens/Settings/OpenSourceAcknowledgementsView.swift`: Silo copyright/licence notice (must be kept).

## Other notes (branding pass)
- Widget/extension targets (DownloadsActivity, NotificationService, TopShelf) have no asset catalogs; they use SF Symbols only. Nothing to replace.
- `iosApp/iosApp/Assets.xcassets/NOTICE` (Silo brand-asset notice) KEPT unchanged — needs owner review now that the artwork is CouchNight's.
- Generator: `.git/cn-branding/apply.py` (local, untracked) reproduces every replacement from `~/couchnight/brand/generated`.
