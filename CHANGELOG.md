# Changelog

All notable changes to `@influto/react-native-sdk` are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.8.0] - 2026-12-14

### Added
- **Friends invite friends:** `getInviteCode()` (the user's personal code, share link
  and the app's terms) and `getInviteStatus()` (friends joined / paid, free days earned,
  running and banked). Needs invites switched on for the app in InfluTo.
- **`codeKind: 'invite'`** for a friend's invite code applied with `setReferralCode()` /
  `applyCode()`. It marks the user as referred (RevenueCat `influto_referral = "true"`), so
  the app shows its referral offer. Earlier SDK versions report such codes as `referral`
  and behave the same.
- `checkAccess()` can return `source: 'invite'` (free days from invites).
- **`errorCode` on `setReferralCode()` results** when a code is refused (`CODE_EXPIRED`,
  `MISSING_USER_ID`, and for invite codes `OWN_CODE`, `ALREADY_INVITED`,
  `EXISTING_CUSTOMER`, `INVITES_OFF`), so apps can show their own translated text.

## [1.7.0] - 2026-10-15

### Added
- **`codeKind` on attribution and `setReferralCode()` results, and `getCodeKind()`.**
  `referral` (a creator's code), `tracking` (a house code that only attributes a
  channel, post or account) or `free_access`. Skip referral offers for `tracking`.

### Changed
- **Tracking codes don't mark the user as referred:** RevenueCat gets
  `influto_referral = "false"` for them (`influto_code` is still set, so purchases
  are attributed). Referral and free-access codes keep `"true"`.
- **`/sdk/track-install` sends only the platform and the per-install id.** Device
  model, screen size, timezone and language are no longer sent: matching never
  used them.

## [1.6.1] - 2026-10-09

### Fixed
- **`setReferralCode()` / `applyCode()` fall back to the user stored by
  `identifyUser()`** when `appUserId` isn't passed (as the web SDK already
  does). Without it the backend rejected free-access codes with
  `MISSING_USER_ID`.
- **A code is stored only after the server accepts it.** `setReferralCode()`
  used to persist the code locally and write the RevenueCat attributes
  (`influto_code`, `influto_referral`) before the backend answered, so a
  rejected code stayed stored and tagged. Both now happen only on
  `success: true`, using the canonical code the server returns. Still
  fail-soft (no throw).
- **Auto-captured Android one-time purchases now carry a price.** Play
  purchases from `expo-iap` / `react-native-iap` have no price, so the
  backend recorded the sale at $0. For products listed in
  `oneTimeProductIds`, auto-capture now looks the product's price + currency
  up through the same IAP library (`fetchProducts` / `requestProducts` /
  `getProducts`, whichever the installed version has) before reporting; if
  the lookup fails it reports without a price as before.

## [1.6.0] - 2026-08-09

### Fixed
- **`checkAttribution()` no longer re-fires `/sdk/track-install` on every cold
  start for organic users.** The organic (non-attributed) result is now
  persisted like the attributed one, so the install ping happens once per
  install. A failed network request still retries on the next launch.

### Added
- Persisted per-install UUID (`@influto/install_id`), sent as `device_id` so
  the backend counts unique devices instead of launches. No permissions, no
  fingerprinting; resets on reinstall by design.
- Deterministic `eventId` for once-only monetization events
  (`trial_started`, `subscription_purchased`, `subscription_renewed`) derived
  from (event type, user, properties) — re-fires across app restarts now
  collapse into a single server-side row even without a caller-supplied id.

### Changed
- `/sdk/track-install` wire body now uses the contract's snake_case field
  names (`device_id`, `os_version`, `screen_resolution`, `device_brand`,
  `device_model`). Previous camelCase bodies were silently dropped by the
  backend (accepted since backend 2026-08-09 via aliases).

## [1.5.0] - 2026-06-15

### Added
- `reportPurchase(options)` — store-direct purchase reporting for apps that
  validate purchases directly with Apple/Google instead of RevenueCat. Pass the
  iOS StoreKit 2 `signedTransaction` (JWS) or the Android Play Billing
  `purchaseToken`; the backend re-verifies the store signature and feeds the same
  commission/attribution pipeline a RevenueCat webhook would. Defaults the
  referral code to the stored `influto_code`. Throws on failure; a `503` means the
  FX rate was momentarily unavailable — retry shortly.
- `ReportPurchaseOptions` and `PurchaseResult` types.
- `'CODE_EXPIRED'` added to the `CodeValidationResult.error_code` union (matches
  the backend `/sdk/validate-code` response and the other InfluTo SDKs).

### Changed
- `ReferralCodeInput` now keeps influencer/campaign names **off by default**.
  `showCampaignName` and `showReferrerName` are opt-in (`false` by default) so the
  influencer's personal name is never disclosed to end users without consent.
- Production error logs in the fail-soft paths (`checkAttribution`,
  `identifyUser`, `trackEvent`, `getActiveCampaigns`) are now gated behind the
  `debug` config flag to avoid noise in release builds.

### Fixed
- Device-signal collection. The previous implementation read
  `require('react-native').DeviceInfo`, which does not exist on the RN core
  module, so every device field was silently `undefined` and `screen_resolution`
  was sent as the literal `"undefinedxundefined"`. Device info now comes from
  zero-dependency sources (`Platform`, `Dimensions`, `Intl`) and optionally
  enriches brand/model/deviceId from `react-native-device-info` if the host app
  already has it installed.

## [1.4.0] - 2026-01-05

### Added
- `appVersion` config option, reported on `/sdk/init` for telemetry.
- Idempotency: `trackEvent` auto-generates a UUID v4 `eventId` when the caller
  omits one, so accidental double-fires produce exactly one event row.

## [1.3.1] - 2026-01-01

### Fixed
- Metro bundler resolution for the `/ui` subpath via a root-level `ui.js` proxy
  and a `react-native` entry in `package.json`.

## [1.1.0]

### Added
- Manual promo code entry: `validateCode()`, `setReferralCode()`, `applyCode()`.
- Pre-built `ReferralCodeInput` UI component (imported from
  `@influto/react-native-sdk/ui`) with full color/font/label customization.
- Auto-prefill of the code when the user arrived via an attribution link.

[1.5.0]: https://github.com/influto/influto-react-native/releases/tag/v1.5.0
[1.4.0]: https://github.com/influto/influto-react-native/releases/tag/v1.4.0
[1.3.1]: https://github.com/influto/influto-react-native/releases/tag/v1.3.1
[1.1.0]: https://github.com/influto/influto-react-native/releases/tag/v1.1.0
