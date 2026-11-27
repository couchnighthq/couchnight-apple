# Branding assets carrying Silo branding (CouchNight fork)

Inventory only. Pass 1 deliberately does not replace any of these; the owner is
preparing CouchNight branding. Asset *names* (e.g. `SiloWordmark`) are referenced
from Swift and stay unchanged; only the image contents should be swapped.

## App icons
| Path | What it is |
|---|---|
| `iosApp/iosApp/Assets.xcassets/AppIcon.appiconset/AppIcon.png` | iOS/iPadOS single-size app icon (1024 px) |
| `iosApp/iosApp/Assets.xcassets/AppIcon.appiconset/AppIcon-mac-*.png` (10 files, 16–512 @1x/@2x) | macOS app icon sizes |
| `iosApp/iosApp/Assets.xcassets/TVAppIcon.brandassets/App Icon.imagestack/Layer0…/Content(.png, @2x.png)` | tvOS Home Screen icon, back layer (parallax) |
| `iosApp/iosApp/Assets.xcassets/TVAppIcon.brandassets/App Icon.imagestack/Layer1…/Content(.png, @2x.png)` | tvOS Home Screen icon, front layer |
| `iosApp/iosApp/Assets.xcassets/TVAppIcon.brandassets/App Icon - App Store.imagestack/Layer0…, Layer1…/Content.png` | tvOS App Store icon layers (1280×768) |

## tvOS Top Shelf
| Path | What it is |
|---|---|
| `iosApp/iosApp/Assets.xcassets/TVAppIcon.brandassets/Top Shelf Image.imageset/Content(.png, @2x.png)` | Static Top Shelf image (referenced by `TVTopShelfPrimaryImage` in `iosApp/iosApp/tvOS-Info.plist`) |
| `iosApp/iosApp/Assets.xcassets/TVAppIcon.brandassets/Top Shelf Image Wide.imageset/Content(.png, @2x.png)` | Wide Top Shelf image (`TVTopShelfPrimaryImageWide`) |

## In-app logos
| Path | What it is |
|---|---|
| `iosApp/iosApp/Assets.xcassets/SiloWordmark.imageset/silo-wordmark-white.svg` | "Silo" wordmark; shown via `SiloWordmarkView` on server setup, profile selection, Home header, Mac sidebar, tvOS top menu bar, Marquee layout |
| `iosApp/iosApp/Assets.xcassets/SiloMark.imageset/silo-mark-flat.svg` | Silo mark (glyph); used in `DesignSystem/Marquee/MarqueeTV.swift` |
| `iosApp/iosApp/Assets.xcassets/SiloProjectIcon.imageset/silo-project-icon-{128,256,512}.png` | Silo project icon; used in `DesignSystem/Marquee/MarqueeControls.swift` |

## Launch screens and brand colours
| Path | What it is |
|---|---|
| `iosApp/iosApp/Assets.xcassets/LaunchBackground.colorset` | iOS launch screen colour (`UILaunchScreen.UIColorName` in `iosApp/iosApp/Info.plist`); tvOS uses an empty `UILaunchScreen` |
| `iosApp/iosApp/Assets.xcassets/AccentColor.colorset` | App accent/tint colour |
| `iosApp/iosApp/Assets.xcassets/Colors/Silo{Primary,Background,Surface,SurfaceVariant,SecondaryText,Success,Error}.colorset` | Silo brand palette used across the UI |

## Repository / store imagery (not shipped in the app)
| Path | What it is |
|---|---|
| `assets/icon.png` | Repository icon |
| `project-images/app-store/iphone/*.jpg`, `project-images/app-store/apple-tv/*.jpg` | App Store screenshots used in README (show Silo UI/wordmark) |
| `project-images/silo-apple-native/`, `silo-companion/`, `silo-tvos/`, `silo-web/` + `*-contact-sheet.png` | Silo-branded screenshot sets |
| `docs/images/**`, `docs/mockups/**`, `docs/tvos-redesign-mockups/shots/**` | Design docs/mockups with Silo UI |

## Not image assets but brand-bearing (for the owner's checklist)
- `iosApp/iosApp/Localizable.xcstrings`, `iosApp/InfoPlist/*/InfoPlist.xcstrings`: product name in UI copy; generated from silo-translations (see CHANGES-FROM-UPSTREAM.md).
- `iosApp/iosApp/Screens/Settings/SiloLegalLinks.swift`: privacy policy (`siloserver.org/privacy`) and source-code links (`github.com/Silo-Server/silo-apple`).
- `iosApp/iosApp/Screens/Settings/OpenSourceAcknowledgementsView.swift`: Silo copyright/licence notice (must be kept).
