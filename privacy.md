---
title: Privacy policy
permalink: /privacy/
lang: en
---

# Privacy policy – Brzi Parking

Last updated: 30 December 2026

Brzi Parking ("we") is a free app for paying for parking by SMS in Novi Sad, Belgrade, Kragujevac and Subotica, Serbia. Contact: [brziparking@gmail.com](mailto:brziparking@gmail.com).

## In short

- No account, sign-up or login.
- Your plates and parking history stay **only on your phone**. We don't receive, store or sell them.
- Your location is used on the phone to find the zone, and we don't receive it. To draw the map around you, the app asks a map service for that part of the city, so **the map service can tell roughly where you are** (see [Map](#map)).
- The app has no ads, analytics, tracking or crash reporting.
- Your plate leaves the phone only in the SMS you send to pay for parking.
- From the internet the app downloads only map tiles and the latest public zone data. Those requests carry no plates or parking history, but they show your IP address, as every internet request does, and which part of the map or which city's zones you need.
- Tips are optional and go only through Google Play or the App Store. We never see your card or bank details.

## What the app keeps on your phone

This data is kept in the app's local database and is not sent to us or anyone else:

| Data                                                                                                                                                                                                           | Why                                                                                                                             |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| Your vehicles' licence plates and names                                                                                                                                                                        | So the payment SMS contains the right plate                                                                                     |
| Parking history, about one year: plate, city, zone, SMS number, message text, time and the price on the zone's price list, and, if location was on, the place where you paid (only for the latest 20 payments) | Countdown, reminders, extending, the list of active parkings and the Costs screen (what parking cost per month and per vehicle) |
| Remembered places: location, zone and time of each payment or manual zone choice                                                                                                                               | So the same zone is suggested straight away the next time you are there                                                         |
| The city you are in or were in last                                                                                                                                                                            | So the app opens with that city's zones                                                                                         |
| Zone data downloaded for your city                                                                                                                                                                             | So you have the latest zones without an app update                                                                              |
| Settings (language, theme, reminders, the vehicle and view chosen in Costs)                                                                                                                                    | So the app works the way you want                                                                                               |
| A note that a tip purchase is not finished yet (only while that is so)                                                                                                                                         | So the app can finish the purchase later and the store doesn't refund it                                                        |

**How long:** parking history is kept from the first day of the same month a year earlier (in November 2026, from 1 November 2025). The app deletes older parkings by itself the next time you pay, and the Costs screen does not show them. The amounts in Costs are worked out on the phone from this history.

**Phone backup:** if automatic backup is on (Google backup on Android, iCloud on iPhone), the system may include this app's data. That backup is kept by Google or Apple under their own rules and is tied to your account; we have no access to it.

## Location

- The app uses your location **only while it is open**, to find the city and the zone you are in and to show the map around you. There is no background tracking.
- The zone is found on the phone. We don't receive your location.
- When the map is shown around you, the map service receives which part of the map is needed, and from that it can tell roughly where you are (see [Map](#map)).
- You can refuse or revoke the permission in your phone's settings. You then pick the zone by hand, and the map opens on the city centre instead of around you.

## The payment SMS

When you pay, the app opens your messaging app with an SMS ready to send to the zone's number (for example 8212 in Novi Sad, 9111 in Belgrade, 8341 in Kragujevac or 9241 in Subotica), and the message text is your licence plate. You send the message from your own number. It is then handled by your mobile operator and by JKP "Parking servis" Novi Sad, JKP "Parking servis" Beograd, JKP "Šumadija" Kragujevac or JKP "Parking" Subotica, depending on the city, under their own privacy rules. We never see it.

## Zone data updates

So that new or changed zones reach you without an app update, the app checks for newer zone data at most once every 8 hours, and only while it is open. It downloads a small file for the city you are in from [GitHub Pages](https://pages.github.com/) (`shaper9.github.io`), checks its digital signature and uses it from the next start.

- The request contains no personal data, plates or location. GitHub sees your IP address and which city's file is asked for, so it can tell which of the supported cities you are probably in, but not where in it. GitHub logs visitors' IP addresses for security purposes, under the [GitHub Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).
- Without internet the app keeps using the zones it already has.

## Map

To show the map, the app downloads pieces of it (map tiles) from the internet, over an encrypted connection. If location is on, those are the pieces around you, on the small map on the home screen too. The app doesn't send your coordinates, your plates or your name, but the pieces it asks for show the area you are in, about 3 km² or less. We use this only to show the map.

- **Android:** from [OpenFreeMap](https://openfreemap.org/privacy/), which uses Cloudflare. The server sees your IP address and which pieces of the map are asked for. According to its policy, OpenFreeMap keeps server logs for at most 7 days (up to 30 days for security incidents) and uses no cookies.
- **iPhone:** from Apple Maps. Apple sees your IP address and which part of the map is shown, under [Apple's privacy policy](https://www.apple.com/legal/privacy/).

Without internet the map doesn't load; everything else still works.

## Reminders

Reminders before your parking ends are scheduled by the phone itself. There is no notification server and nothing is sent off the phone. The app asks for permission to show them; you can turn them off in the app or in your phone's settings, and everything else still works.

## Tips (optional)

The app is free and nothing in it is locked. If you want, you can leave a tip under Settings. A tip unlocks nothing.

- A tip is a purchase in **Google Play** (Android) or the **App Store** (iPhone). Google or Apple handle the payment, your payment details and any refund, under their own privacy policies ([Google](https://policies.google.com/privacy), [Apple](https://www.apple.com/legal/privacy/)).
- Only while the tip screen is open does the app connect to the store, to show the prices and to make the purchase.
- We never get your card or bank details. We see a sale only in the reports Google or Apple give sellers (for example which tip, the price, the date and the country).
- The app keeps no record of your tips. It only keeps a note on the phone while a purchase is not finished yet, so it can finish it later; the note is removed once it is.

## What we don't do

We have no server holding your data. We use no ads, analytics, tracking tools or crash reporting. We don't sell data. The internet services named above (GitHub Pages for zone data, OpenFreeMap or Apple Maps for the map) get only what is described there, because the app can't show the map or update the zones without it. The app never sends them your plates or parking history. Tips are handled entirely by Google or Apple.

## Deleting your data

- In the app: **Settings → Delete all data** removes vehicles, parking and cost history, remembered places and settings.
- Uninstalling the app removes all of its data (except a phone backup, if you have one; delete that in your Google or Apple account settings).

## Children

The app is not directed at children and collects no data about them.

## Your rights

We don't receive your personal data, so we have nothing to show, correct or delete: your plates, history and places are on your phone and under your control. We have no access to the map service's or GitHub's logs; for those, contact them under their privacy policies linked above. For data from SMS payments, contact your mobile operator or your city's parking company (JKP). If you believe your rights have been violated, you can complain to Serbia's [Commissioner for Information of Public Importance and Personal Data Protection](https://www.poverenik.rs).

## Changes

If the app gains anything that changes this policy (for example a new city or a new kind of internet connection), we will update this text and the date at the top first.
