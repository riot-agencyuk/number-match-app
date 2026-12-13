# Google Play listing: Tenfold: World Tour

Package name: `com.tenfoldgame.worldtour` (already set in the Android project, cannot change after the first upload).

## 1. Get the app file (.aab)

1. Make the upload key once on your Mac (Terminal). Pick a password and write it down:
   ```
   keytool -genkey -v -keystore ~/tenfold-upload.keystore -alias tenfold -keyalg RSA -keysize 2048 -validity 10000
   ```
   Keep `tenfold-upload.keystore` and its password safe (e.g. in a password manager). Never put it in the repository.
2. GitHub → repository → **Settings → Secrets and variables → Actions → New repository secret**, add four secrets:
   - `ANDROID_KEYSTORE_BASE64`: run `base64 -i ~/tenfold-upload.keystore | pbcopy`, then paste
   - `ANDROID_KEYSTORE_PASSWORD`: the password
   - `ANDROID_KEY_ALIAS`: `tenfold`
   - `ANDROID_KEY_PASSWORD`: the same password (keytool uses the store password unless you gave another)
3. GitHub → **Actions → Android build → Run workflow** (branch `master`).
4. When it's green, open the run → **Artifacts** → download **tenfold-google-play-aab** → unzip → `app-release.aab`.
   (**tenfold-test-apk** is a test copy you can install straight on an Android phone.)

Every run gets a higher version code automatically, so each new upload is accepted.

## 2. Create the app in Play Console

play.google.com/console → **Create app**
- App name: `Tenfold: World Tour`
- Default language: English (United Kingdom)
- App or game: **Game** · Free or paid: **Free**
- Tick the declarations → Create

## 3. Store listing (Grow → Store presence → Main store listing)

- **App name** (30): `Tenfold: World Tour`
- **Short description** (80): `Match numbers that make 10 and travel the world, one city puzzle at a time.`
- **Full description** (4000): the Description from `app-store-listing.md`
- **App icon**: `store/screenshots/play-icon-512.png`
- **Feature graphic**: `store/screenshots/play-feature-1024x500.png`
- **Phone screenshots**: `store/screenshots/android-1.png` … `android-6.png` (1080×1920)
- Tablet screenshots: optional, skip
- **Category** (Store settings): Game → **Puzzle**. Tags: Puzzle, Number, Casual, Offline
- **Contact email**: `tenfoldgame.support@gmail.com` · Website: `https://riot-agencyuk.github.io/number-match-app/`

## 4. App content (Policy → App content), answer each card

- **Privacy policy**: `https://riot-agencyuk.github.io/number-match-app/privacy-policy.html`
- **App access**: All functionality is available without special access
- **Ads**: **Yes, my app contains ads**
- **Content rating**: start questionnaire → category **Puzzle / Game** → answer **No** to violence, sexuality, language, drugs, gambling, user interaction, sharing location, digital purchases. Expect **PEGI 3 / Everyone**.
- **Target audience**: tick **13–15, 16–17, 18+** only. "Could your store listing unintentionally appeal to children?" → **No**.
  (Ticking under-13 brings in Google's Families rules and needs a different ad setup.)
- **News app**: No · **COVID-19 app**: No · **Government app**: No · **Financial features**: None · **Health**: None
- **Advertising ID**: **Yes**, used for **Advertising or marketing**
- **Data safety** (from Google's AdMob guidance):
  - Does your app collect or share any of the required user data types? **Yes**
  - Is all collected data encrypted in transit? **Yes**
  - Do you provide a way for users to request deletion? **No** (no accounts; progress stays on the phone)
  - Data types, each **Collected: Yes, Shared: Yes, Processed ephemerally: No, Required (users can't turn off)**:

    | Data type | Purposes |
    |---|---|
    | Location → **Approximate location** | Advertising or marketing, Analytics, Fraud prevention |
    | App activity → **App interactions** | Advertising or marketing, Analytics |
    | App info and performance → **Crash logs**, **Diagnostics** | Analytics, Fraud prevention |
    | Device or other IDs → **Device or other IDs** | Advertising or marketing, Analytics, Fraud prevention |

## 5. Testing, then production

- **Personal developer account** (created after Nov 2023): Google requires a **closed test with at least 12 testers, opted in for 14 days in a row**, before you can apply for production.
  1. Test → **Closed testing** → Create track → **Create release** → upload `app-release.aab`
     (accept **Play App Signing** when asked).
  2. Release name `1.0`. Release notes:
     ```
     First release of Tenfold: World Tour.
     ```
  3. **Testers** tab → add a Google group or a list of Gmail addresses (12+) → copy the opt-in link and send it.
  4. After 14 days: Dashboard → **Apply for production** → answer the questions → then Production → Create release → same .aab (or a newer one).
- **Organisation account**: you can skip the 12-tester rule and go straight to Production → Create release.

Review usually takes a few hours to 7 days.

## 6. After approval: AdMob

AdMob → Apps → **Tenfold (Android)** → App settings → **Link to app store** → find it on Google Play.
The same `https://riot-agencyuk.github.io/app-ads.txt` covers Android: click **Check for updates** in the app-ads.txt tab.

## Notes
- Game Center is iPhone-only. On Android the leaderboards and awards inside the game still work; they just aren't sent to Game Center.
- To update later: push changes → run **Android build** → upload the new .aab as a new release.
