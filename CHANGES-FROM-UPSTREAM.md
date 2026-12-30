# Changes from upstream (Silo-Server/silo-apple)

Checklist for every upstream merge. One line per modified upstream file.

## Rename pass 1 (product name + app identifiers)
- `README.md` — CouchNight fork header added at the top.
- `iosApp/project.yml` — `bundleIdPrefix` `org.siloserver.silo` → `net.couchnight.app`.
- `iosApp/Signing/Silo.xcconfig` — iOS bundle ID → `net.couchnight.app`.
- `iosApp/Signing/SiloTV.xcconfig` — tvOS bundle ID → `net.couchnight.app`.
- `iosApp/Signing/SiloMac.xcconfig` — macOS bundle ID → `net.couchnight.app`.
- `iosApp/Signing/SiloTVTopShelf.xcconfig` — Top Shelf bundle ID → `net.couchnight.app.topshelf`.
- `iosApp/Signing/SiloNotificationService.xcconfig` — bundle ID → `net.couchnight.app.NotificationService`.
- `iosApp/Signing/SiloDownloadsActivity.xcconfig` — bundle ID → `net.couchnight.app.DownloadsActivity`.
- `iosApp/Signing/Local.xcconfig.sample` — comment: default IDs/team owner updated.
- `iosApp/Silo.entitlements`, `iosApp/SiloTV.entitlements`, `iosApp/SiloMac.entitlements`, `iosApp/TopShelf/TopShelf.entitlements`, `iosApp/NotificationService/NotificationService.entitlements` — App Group → `group.net.couchnight.app`, keychain group → `$(AppIdentifierPrefix)net.couchnight.app.shared`.
- `iosApp/Silo.personal.entitlements`, `iosApp/SiloTV.personal.entitlements`, `iosApp/SiloMac.personal.entitlements`, `iosApp/TopShelf/TopShelf.personal.entitlements`, `iosApp/NotificationService/NotificationService.personal.entitlements` — keychain group → `net.couchnight.app.shared`.
- `iosApp/iosApp/Info.plist` — `CFBundleDisplayName`/`CFBundleName` → CouchNight; `CFBundleURLName` → `net.couchnight.app`; `SiloKeychainAccessGroup` → `net.couchnight.app.shared`.
- `iosApp/iosApp/tvOS-Info.plist` — same as iOS Info.plist.
- `iosApp/macOS-Info.plist` — added `CFBundleDisplayName` CouchNight, `CFBundleName` → CouchNight; auth-callback `CFBundleURLName` → `net.couchnight.app.auth-callback`; keychain group.
- `iosApp/TopShelf/Info.plist` — `CFBundleDisplayName` → CouchNight; keychain group.
- `iosApp/NotificationService/Info.plist` — `CFBundleDisplayName` → CouchNight; keychain group.
- `iosApp/DownloadsActivity/Info.plist` — `CFBundleDisplayName` → "CouchNight Downloads".
- `iosApp/iosApp/Shared/SharedStorage.swift` — `appGroup` and `SideloadKeychainFallbackPolicy.canonicalAccessGroup` string literals to match the new entitlements.
- `iosApp/Tests/ProfileLaunchPolicyTests.swift` — test literal for the unprefixed keychain group.
- `iosApp/iosApp/tvOS/Screens/Settings/TVSettingsView.swift` — tvOS Settings version label "Silo x.y" → "CouchNight x.y".
- `iosApp/iosApp/macOS/PlayerView.swift` — macOS player window-title fallback "Silo" → "CouchNight".
- `fastlane/Appfile`, `fastlane/Matchfile`, `fastlane/Fastfile` — bundle IDs for signing/TestFlight lanes.
- `scripts/ci/fastlane.test.rb`, `scripts/ci/fastlane-test-helper.rb` — test fixtures follow the Fastfile bundle IDs.
- `docs/mac-builder.md`, `docs/release/ci-release.md` — default bundle ID references.

## Rename pass 2 (owner decisions 2026-11-27)
- `iosApp/iosApp/Localizable.xcstrings`, `iosApp/InfoPlist/{iOS,macOS,tvOS}/InfoPlist.xcstrings`, `.silo-translations` — regenerated with `scripts/sync-translations --local` from couchnighthq/couchnight-translations `rename/pass1` @ 260a5d0 (pin `local-260a5d074387`). Re-sync on every upstream merge.
- `iosApp/iosApp/Info.plist`, `iosApp/iosApp/tvOS-Info.plist`, `iosApp/macOS-Info.plist` — English `NSLocalNetworkUsageDescription` matches the re-synced InfoPlist catalogs.
- `iosApp/project.yml`, `iosApp/Silo.xcodeproj/project.xcworkspace/xcshareddata/swiftpm/Package.resolved` — AetherEngine URL → `https://github.com/couchnighthq/AetherEngine`, same revision `f470d8dc…`.
- `THIRD_PARTY_NOTICES.md`, `iosApp/Resources/OpenSourceLicenses/README.txt` — AetherEngine exact-source link → couchnighthq fork; upstream Silo-Server/AetherEngine credit and PR links kept.
- `iosApp/iosApp/Shared/Diagnostics/DiagnosticsDestination.swift` — `DiagnosticsDestinationChoice.isHostedOffered = false`; the destination store reads/stores `.hosted` as `.selfHosted` (default was `.hosted`).
- `iosApp/iosApp/Shared/Diagnostics/DiagnosticsViewModel.swift` — `setDestination` goes through the store's coercion.
- `iosApp/iosApp/Screens/Settings/DiagnosticsSettingsView.swift`, `iosApp/iosApp/tvOS/Screens/Settings/TVDiagnosticsDestinationScreen.swift` — Hosted diagnostics option hidden behind `isHostedOffered`.
- `iosApp/iosApp/Screens/Settings/SiloLegalLinks.swift` — source-code link → `https://github.com/couchnighthq/couchnight-apple`.
- `iosApp/iosApp/Shared/AppleDeviceIdentity.swift` — `X-Silo-Client` value → "CouchNight iPhone/iPad/Apple TV/Mac" (default "CouchNight").
- `iosApp/iosApp/Control/iOS/SiloControl{Browser,Client,MiniBar,RemoteView}.swift` — "Silo TV" fallback target name → "CouchNight TV".
- `iosApp/iosApp/Control/tvOS/TVControlReceiver.swift`, `RemotePlaybackIdentityManager.swift` — English messages to the phone and fallback server name → CouchNight.
- `iosApp/iosApp/Navigation/UICustomizationPreferences.swift`, `Networking/SubtitleSearchModels.swift`, `Networking/ServerDiscovery.swift`, `Components/MediaActionFeedback.swift`, `Components/SiloWordmarkView.swift`, `ContentView.swift`, `Screens/Settings/SettingsViewModel.swift` — hard-coded user-visible "Silo" → CouchNight (server-name fallbacks, English messages, wordmark accessibility label).
- `iosApp/Tests/{LegalNoticesTests,DiagnosticsViewModelTests,CollectionsViewModelTests,ExternalSignInTests,NetworkSignInTests,SiloControlTests,SubtitleSyncTests,UpdateRequirementTests}.swift` — follow the changes above; new test that hosted diagnostics is not offered.

## Branding pass (2026-11-27)
- `iosApp/iosApp/Assets.xcassets/AppIcon.appiconset/*.png` — CouchNight iOS (1024, no alpha) and macOS (16–1024) icons.
- `iosApp/iosApp/Assets.xcassets/TVAppIcon.brandassets/**/*.png` — CouchNight tvOS icon layers (@1x/@2x/App Store) and Top Shelf / Top Shelf Wide.
- `iosApp/iosApp/Assets.xcassets/SiloWordmark.imageset/silo-wordmark-white.svg` — CouchNight wordmark on the same 764×400 canvas.
- `iosApp/iosApp/Assets.xcassets/SiloMark.imageset/` — SVG replaced by `silo-mark-flat.png`/`@2x`/`@3x` (CouchNight mark, raster) and `Contents.json` updated.
- `iosApp/iosApp/Assets.xcassets/SiloProjectIcon.imageset/*.png`, `assets/icon.png` — CouchNight icon.
- `iosApp/iosApp/Theme/Colors.swift` — `siloIconField` (only used behind the mark on the setup app icon) → indigo `#1D1238`; `DesignSystem/Marquee/MarqueeTV.swift` doc comment.

## Brand refresh: "Projectionist head" mark (2026-12-21)
Same files as the branding pass, contents replaced in place (same names, pixel sizes, PNG modes; `Contents.json` untouched) with couchnight-brand `dist/assets` art: the plush play mark became the "Projectionist head" camera mark and the wordmark is one colour (cream).
- `iosApp/iosApp/Assets.xcassets/AppIcon.appiconset/*.png` — new iOS and macOS icons.
- `iosApp/iosApp/Assets.xcassets/TVAppIcon.brandassets/**/*.png` — new tvOS icon layers, Top Shelf and Top Shelf Wide.
- `iosApp/iosApp/Assets.xcassets/SiloWordmark.imageset/silo-wordmark-white.svg` — one-colour cream wordmark, same 764×400 canvas.
- `iosApp/iosApp/Assets.xcassets/SiloMark.imageset/silo-mark-flat{,@2x,@3x}.png` — camera mark fitted inside the existing pixel boxes.
- `iosApp/iosApp/Assets.xcassets/SiloProjectIcon.imageset/*.png`, `assets/icon.png` — new icon master.

## Added files (not upstream)
- `CHANGES-FROM-UPSTREAM.md`, `BRANDING-ASSETS.md`.

## Intentionally NOT changed in pass 1
- Targets, schemes, `PRODUCT_NAME` (Swift module names `Silo`/`SiloTV`), folders, Swift types.
- (Pass 2 handled the string catalogs and the AetherEngine pin; see below.)
- Kept in pass 2 as well: `silo-ios`/`silo-tvos`/`silo-macos` realtime protocol client ids, diagnostics report payload text ("Silo did not shut down cleanly…", contract fixture), `PlayerViewModel.connectionLostMessage` English failure token, `AetherPlaybackController` activity reason, AGPL/legal notice text in `OpenSourceAcknowledgementsView`, `siloserver.org/privacy` link, the hosted-diagnostics code path itself.
- `silo://` / `continuum://` deep-link schemes and the `org.siloserver.silo:/auth/callback` OAuth redirect scheme (emitted by the Silo server/web/Roku).
- Logger subsystem fallbacks, dispatch-queue labels, cache names, keychain service/account prefix, BGTask and background URLSession identifiers (`org.siloserver.silo.*` internal strings).
- `X-Silo-*` headers, `_silo*._tcp` Bonjour types, `siloserver.org` problem URLs, `Silo*` Info.plist keys.

## Owner's Figma slot exports (2026-12-21)
The refresh above is replaced with the owner's per-slot Figma exports (couchnight-brand `art/figma/slots/`), used as-is, uniformly downscaled, or converted without a visual change; nothing is rebuilt or recomposited.
- `iosApp/iosApp/Assets.xcassets/AppIcon.appiconset/*.png` — App icon export (1024, RGB) and its uniform downscales for every macOS size (square, full bleed; the rounded/shadowed macOS shape is gone, as no export provides it).
- `iosApp/iosApp/Assets.xcassets/TVAppIcon.brandassets/**/*.png` — tvOS back/front layer exports (400×240 @1x/@2x; the front @2x is the 1280×768 App Store front downscaled to 800×480, the same layout), App Store layers (1280×768) and Top Shelf / Top Shelf Wide (@1x/@2x), all as exported.
- `iosApp/iosApp/Assets.xcassets/SiloWordmark.imageset/` — `silo-wordmark-white.svg` replaced by `silo-wordmark.png`, the 764×400 phone app logo export byte for byte; `Contents.json` updated. The owner's logo SVG embeds the mark as a raster pattern, which asset-catalog SVGs don't reliably render.
- `iosApp/iosApp/Assets.xcassets/SiloMark.imageset/silo-mark-flat{,@2x,@3x}.png` — Android adaptive foreground export (432, mark on transparent) downscaled to 77/154/231 px (was a 79×77 tight crop).
- `iosApp/iosApp/Assets.xcassets/SiloProjectIcon.imageset/*.png`, `assets/icon.png` — App icon export downscaled (128/256/512, 256).
