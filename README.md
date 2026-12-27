# soundpull-legal

Legal & support pages for the **SoundPull** app on iOS and Android (`com.naruberio.soundpull` on both),
served via GitHub Pages at <https://naruberio.github.io/soundpull-legal/>.

The Privacy Policy, Terms of Use and Support pages cover both platforms (KAN-1227).
iPhone-only sections say so in their headings; Android is described in its own sections
(`#android` and `#android-*` in the Privacy Policy, `#google` in the Terms, `#android` in Support).
The Android sections describe the first Google Play release, in which transcription is hidden and
`RECORD_AUDIO` is not declared (soundpull-app PR #141). When the Android app's features, permissions or
button labels change (`src/i18n/androidOverrides.ts`), update these sections in all 11 languages in the same change.

SoundPull extracts the audio track from your own videos as M4A (AAC), fully on-device.

## Pages

English is the canonical/primary language (the App links to the unsuffixed URLs below).
Each page has a language bar linking to all 11 supported languages.

| Page | English (canonical) URL |
|------|-------------------------|
| Privacy Policy | `/privacy-policy` (`privacy-policy.html`) |
| Terms of Use | `/terms` (`terms.html`) |
| Support | `/support` (`support.html`) |
| Index / product entrance | `/` (`index.html`) |

Localized variants follow the pattern `<page>-<lang>.html`, e.g. `privacy-policy-ja.html`.

### How-to guides (KAN-944, soundpull-app D-57)

Job-specific pages in en / ja / de only (not the 11 languages above). They share `guide.css`.

| Page | English URL |
|------|-------------|
| Extract audio from a video | `guide-extract-audio.html` |
| Convert a voice memo to MP3 | `guide-voice-memo-mp3.html` |
| Merge audio files | `guide-merge-audio.html` |

Button names in the steps must match the App's UI strings word for word (`soundpull-app/src/i18n/index.ts`).
When the App's labels change, update these pages in the same change.

Do not add text that points readers to free alternatives (Shortcuts, GarageBand, online converters, "you may not need MP3"),
whether in sections, FAQ answers, meta descriptions or the index blurb (KAN-948 / KAN-949, soundpull-app D-58 / D-59).
The voice-memo section explaining iPhone has no built-in way (and that renaming the file is not a conversion) stays.
Do not add limits of SoundPull itself (DRM, iOS version, no crossfade, MP3 re-compression) to the guides either
(KAN-949, soundpull-app D-59). DRM stays on the Support and Terms pages; the iOS requirement stays on the Support page.
The index blurb does not mention subtitles, matching the App Store listing (KAN-950, soundpull-app D-55 / D-60).
Subtitles stay on the Support, Privacy and Terms pages, which describe what the App does.

Each guide carries a `HowTo` + `FAQPage` JSON-LD block built from its visible steps (`ol.steps`) and FAQ (`dl.faq`)
word for word (KAN-1242). When the steps or the FAQ change, change the JSON-LD in the same edit.
Each guide has 3 FAQs; the third repeats a fact already stated on the same page (no new claims).
The App Store link carries `ct=spweb-<guide>-<lang>` and the Google Play link a `referrer` with
`utm_campaign=spweb-<guide>-<lang>`. The App Store link has no `pt`, so App Analytics does not list it as a campaign;
read it from Web Referrer instead. The steps describe the iPhone app; the Google Play link is labelled as the Android version
and makes no claim about Android features.

### Android how-to guides (KAN-1318)

Job-specific pages for the Android app, in en / ja only. They share `guide.css` and follow the same rules as the guides above
(no free alternatives, no limits of SoundPull, JSON-LD copied word for word from `ol.steps` and `dl.faq`, 3 FAQs).

| Page | English URL |
|------|-------------|
| Convert a video to MP3 on Android | `guide-android-video-to-mp3.html` |
| Convert a voice recording to MP3 on Android | `guide-android-recording-mp3.html` |

- Button names must match the Android app word for word: `soundpull-app/src/i18n/index.ts` with the Android overrides in
  `src/i18n/androidOverrides.ts` applied (Google Play release 1.6.0 = tag `android-release-2`). When the Android labels change, update these pages.
- Describe only what the Android release has. Leave out transcription, FLAC / ALAC / AIFF and the quality settings, which are hidden on Android.
  Do not make merging the subject of a page until the merge fix (soundpull-app D-96) is on Google Play.
- Save to device (and with it the ringtone list) appears only on Android 10 and later, so those steps say "(Android 10 and later)",
  as the Google Play listing does. Do not add other version requirements.
- Do not name other companies' apps (recorder apps, galleries, file managers); use the generic words.
- The Google Play link comes first and carries `utm_campaign=spweb-<guide>-<lang>`; the App Store link carries `ct=spweb-<guide>-<lang>`.
  Each page links to its iPhone counterpart, and the iPhone guides in en / ja link back to both Android pages.

### Top page (KAN-1162)

`index.html` is the product entrance: what the App does, its main uses on iPhone with a link to the App Store
(`https://apps.apple.com/app/id6780130646`), its main uses on Android with a link to Google Play
(`https://play.google.com/store/apps/details?id=com.naruberio.soundpull`, with `referrer` `utm_medium=top`, `utm_campaign=spweb-top-en`; KAN-1318),
then the guides (one table per OS) and the policy table. The Google Play link is a text button like the App Store one, not Google's badge.
The Android uses list only features of the Android release (see the Android how-to guides above).
It carries a JSON-LD `@graph` with one `SoftwareApplication` per OS (name, description, operatingSystem, applicationCategory, store URL, dateModified).
The two are kept apart because the features differ between iOS and Android.
Do not add `offers` or any price, and do not say the App is paid, so a price change never needs a page edit.
Without `offers` and a rating, Google does not show it as a software rich result and Search Console may list it as invalid; that is accepted, so do not add a price to clear the warning.
Do not name the publisher or mention that it is made by one person in the blurb or the JSON-LD.
`support.html`, `support-ja.html` and `support-de.html` carry a `FAQPage` JSON-LD block. Each answer takes whole sentences from the page, sometimes only some of them, so update it when the page text changes.
Leave out free alternatives, limits of the App, prices, any hint that the App is or is not paid, the publisher and any mention that it is made by one person (soundpull-app D-58 / D-59).
When the uses or the blurb change, update the `<title>`, the meta description, `description` and `dateModified` in the JSON-LD and the visible "Updated" date together.

### Discovery files

- `sitemap.xml` lists every page. Update it when pages are added or removed
  (the guides also carry their en / ja / de alternates there; the Android guides carry en / ja).
  Search engines read it only after it is registered in Bing Webmaster Tools or Google Search Console:
  there is no robots.txt at the host root (`naruberio.github.io`) to point to it, and IndexNow does not read sitemaps.
- `<32 hex>.txt` is the IndexNow key (public by design). After publishing changed pages,
  notify IndexNow with `keyLocation` pointing at this file.

## Languages (11, D-06)

en (primary) · ja · zh-Hant · es · pt-BR · de · fr · ko · id · vi · th

## Notes

- Static HTML only — no build step. `.nojekyll` disables Jekyll so files are served as-is.
- The App (`soundpull-app`) references these URLs in `src/shared/legal.ts`.
- Publisher: naruberio · Contact: konpei.work@gmail.com
