# dazzcam-config

Remote config for the Dazz Cam Android app. **Version 1.0.0 reads `config.json`; version 1.1.0 and later read `config-V2.json`** (same keys, same places). The app reads its file from:

1. `https://raw.githubusercontent.com/th3fouad1/dazzcam-config/main/config.json` (primary, updates within ~5 minutes)
2. `https://cdn.jsdelivr.net/gh/th3fouad1/dazzcam-config@main/config.json` (backup, can lag up to ~12 hours)
3. The last valid file saved on the phone
4. The defaults built into the app

An invalid file (broken JSON, or no `app_config` object) is ignored, and the phone keeps its last good one.
Always check the JSON is valid before you commit (e.g. paste it into https://jsonlint.com).
A key you leave out keeps the app's default.

## Testing

`config-test.json` is the file for test builds (debug, or a release built with `-PtestAds`). It has only Google's test ad units.
`config-test-applovin.json` is the same for AppLovin (`-PtestAds=applovin` builds): AppLovin's public demo SDK key and placeholder ad units until the real MAX IDs are put in.
Change that file to test; `config.json` is live for real users.

## Keys

| Section | Key | Meaning |
|---|---|---|
| force_update | min_version_code | Builds below this are blocked until they update |
| force_update | latest_version_code | Builds below this get an "Update" dialog |
| force_update | is_mandatory | true: builds below latest_version_code are blocked too |
| force_update | title, message, update_url, positive_button, negative_button | Texts and link (empty = app defaults) |
| play_store_protection | is_active | true: release builds not installed from Google Play are blocked (debug builds never are) |
| play_store_protection | title, message, button_text, play_store_url | Texts and link of the block screen |
| features | all_free | true: every camera is free for everyone (ads unchanged) |
| features | show_pro_banner | Version 1.0.0 only: Pro card on top of the camera picker (Pro was removed in 1.1.0) |
| features | share_rewards_enabled, points_per_share, share_daily_limit, points_unlock_cost, points_unlock_hours | Share-the-app points |
| ads | show_ads | Master switch for every ad |
| ads | show_banner, show_interstitial, show_native, show_app_open | One switch per format |
| ads | show_picker_banner | Banner under the camera picker, from 1.1.0 (needs show_banner true as well) |
| ads | interstitial_click_interval, interstitial_min_seconds, interstitial_grace_sessions | Interstitial pacing |
| ads | native_every | One native ad after every N gallery photos (12 = after 4 rows) |
| ads | app_open_min_background_seconds, app_open_min_interval_seconds | App Open pacing |
| ads | reward_unlock_hours, reward_fallback_grant | Rewarded unlock |
| ads | banner_id, interstitial_id, rewarded_id, native_id, app_open_id | Ad unit IDs (`ca-app-pub-…/…`). Empty or invalid = no ad of that format from 1.1.0 (1.0.0 shows the built-in ID). Ignored in debug builds. The AdMob App ID (`~`) cannot be set here. |
| ads | provider | From 1.1.0: `"admob"` (default) = AdMob alone; `"applovin"` = AppLovin MAX, where AppLovin, AdMob, Unity Ads, Liftoff (Vungle) and Meta bid. Applies the next time the app is started from closed |
| ads.applovin | sdk_key | AppLovin SDK key. Empty = the app stays on AdMob |
| ads.applovin | banner_id, interstitial_id, rewarded_id, native_id, app_open_id | MAX ad unit IDs (16 characters). Empty or invalid = no ad of that format while on AppLovin |
| legal | privacy_policy_url, contact_email | Shown in Settings when set |
| legal | share_message | Replaces the share text (put the store link in it) |
