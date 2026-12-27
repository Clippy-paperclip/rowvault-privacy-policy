---
lang: en-GB
locale: en_GB
title: "Privacy Policy for Row Vault: PM5 Rowing"
description: "Privacy policy for Row Vault: PM5 Rowing — how the app handles Concept2 PM5 workout data, iCloud, Apple Health, Concept2 Logbook, and diagnostics."
---

English · [Nederlands](nl/) · [Français](fr/) · [Deutsch](de/)

# Privacy Policy for Row Vault: PM5 Rowing

**Effective date: 19 December 2026**

This is the privacy policy for **Row Vault: PM5 Rowing** (“Row Vault”, “the app”), a Concept2 PM5 rowing training and analytics app for Apple devices.

I’m Laurens van Oorschot, a solo developer based in Tunbridge Wells, United Kingdom. I built Row Vault, and I’m the person responsible (the “data controller”) for any personal data I handle in connection with the app.

This policy explains what the app does with your information, what I can and cannot see, and your rights under UK GDPR. If anything is unclear, email me at **laurensoorschot@icloud.com**.

---

## The short version

Most of what Row Vault does stays on your own devices, or in accounts that belong to you (your iCloud, and optionally your Concept2 Logbook). I do not run user accounts of my own for the app, and I cannot see your workouts unless you choose to send me a diagnostics file.

I do not use analytics, advertising, or tracking, and I do not sell your information.

---

## Information the app uses

### Workout data from your Concept2 PM5

When you connect a Concept2 PM5 monitor, Row Vault reads workout data from it over Bluetooth. That data is used in the app on your device so you can review and analyse your training.

I do not receive this data automatically. It stays on your device unless you choose to send it somewhere else (for example, to your Concept2 Logbook, to Apple Health, or in a diagnostics file).

### Concept2 Logbook (optional)

You can connect your own Concept2 Logbook account and upload workouts from Row Vault to it. This is optional. You don’t have to use Logbook to use the app, though it is strongly recommended if you want to get the most out of Row Vault.

If you choose to connect, the app sends you to Concept2 to sign in (OAuth). You grant the app permission to read your Logbook profile and to add or update workouts (`user:read` and `results:write`). The app stores the access and refresh tokens it needs in the Keychain on your device, not on any server of mine. I cannot see those tokens or your Logbook.

When you upload a workout, Concept2 receives the workout details (for example date, distance, time, splits, stroke data, calories, and heart rate if it was recorded), plus some technical metadata such as the app and device type, PM5 firmware, the monitor’s serial number, and, where relevant, a description of the heart-rate belt. The app also reads your Logbook profile so it can show that you are signed in (your Logbook user id, name or username, and similar account details).

That information goes to Concept2, not to me. From that point, Concept2 is responsible for it under its own privacy policy:

[https://www.concept2.com/privacy](https://www.concept2.com/privacy)

You can disconnect Logbook in the app at any time. That will not automatically delete workouts already in your Logbook; you would need to manage those in your Concept2 account.

### Apple Watch, iPhone and iPad (via your iCloud)

If you use Row Vault across an Apple Watch, iPhone and iPad, the app can relay Watch data via the iPhone to the iPad using your own iCloud account. This is Apple’s iCloud acting for you. I cannot access that data.

How Apple handles iCloud data is covered by Apple’s privacy policy and the settings on your Apple ID.

### Apple Health (HealthKit)

If you allow it, Row Vault can write your rowing workouts to Apple Health, including distance, active energy, heart rate, rowing speed and heart-rate recovery, so they appear alongside your other activity.

On iPhone, the app may also read workout and heart-rate data from Apple Health, for example to use HealthKit heart rate as a fallback when a chest belt or Watch reading is not available. That happens only with your permission, which you can change in iOS Health or Settings, or by turning Apple Health integration off in the app.

HealthKit data is used only to provide the app’s training features for you, on your devices. It is never used for advertising, marketing, or data mining, and it is never sold or shared with third parties for those purposes. I do not use HealthKit data to track you across apps or websites. If you also upload a workout to Concept2 Logbook, heart rate that is part of that workout may be included in the Logbook upload, as described above.

### Diagnostics you choose to send to support

The app has a workout diagnostics recorder. On new installs it is on by default, and you can turn it off at any time in Settings. While it is on, it writes a log of technical events from the app and, if applicable, the Watch. That log stays on your device. It is never uploaded automatically, and I don’t receive it unless you choose to export it as a file and share it with me (for example by email) when you want help.

A diagnostics file is a timestamped list of events. It can include:

- app and operating-system version
- technical events about PM5 Bluetooth, Watch connectivity and iCloud relay
- workout metrics such as distance, pace, stroke rate, watts and stroke counts
- heart-rate values and heart-rate source (Watch, HealthKit, chest belt or similar)
- session and workout identifiers (internal IDs, not your name)
- the PM5 monitor’s serial number, and heart-rate belt hardware identifiers
- some raw monitor/Bluetooth (CSAFE) frame details used for debugging

It is not meant to include your email address, your name, your Concept2 Logbook user id, or OAuth tokens. Because recording is on by default, a log can cover several days of sessions, so it may contain a detailed history of workouts and heart rates. It stays on your device unless you share it, and you can delete it in the app at any time.

I only see a diagnostics file if you choose to send it to me. I use it only to investigate and reply to your support request. I don’t use it for advertising, analytics or profiling, and I don’t sell it.

I delete support emails and diagnostics once the issue is resolved.

---

## What I don’t do

- I don’t show ads, and I don’t use your information for marketing.
- I don’t use analytics or tracking (including the advertising identifier) to follow you across apps or websites.
- I don’t require you to create an account with me, and I don’t run a Row Vault user database of my own.
- I don’t sell your information.

---

## Who is responsible, and why I handle data

For information that stays on your devices, or that lives only in your iCloud, I am not collecting it and I am not the controller of it. You (and, where relevant, Apple) are in control of that information.

If you connect Concept2 Logbook, Concept2 is the controller of the account and workout data you upload there, under its own policy.

If you email me or send a diagnostics file, I am the data controller for what you send. I handle it because you have asked me for help (your consent), and only for that purpose.

I do not make automated decisions about you, and I do not share support emails or diagnostics with third parties for their own use. My email or device providers may store a message as part of delivering ordinary email or device services.

---

## How long information is kept

- **On your devices:** you control this. Deleting the app will remove data the app stored locally, unless you have also saved it elsewhere (for example in Health, iCloud, or Logbook). You can also delete a stored diagnostics log in the app.
- **Your iCloud and Concept2 Logbook:** kept according to Apple’s and Concept2’s own policies and your settings, not mine.
- **Diagnostics and support emails you send me:** deleted once the issue is resolved.

---

## Your rights (UK GDPR)

If I hold personal data you’ve sent me, you can ask to:

- access it
- correct it
- delete it
- restrict or object to my use of it
- receive a copy of it (data portability)

You also have the right to complain to the UK Information Commissioner’s Office (ICO) at [https://ico.org.uk](https://ico.org.uk).

To use these rights, email **laurensoorschot@icloud.com**. I may need to check that the request is really from you.

For workouts and settings that exist only on your device, in your iCloud, or in your Concept2 Logbook, the most direct way to access, change, or delete them is in the app or in those accounts. I’m happy to help you find the right place if you get in touch.

---

## Children

Row Vault is not directed at children under 13, and I do not knowingly collect personal data from children under 13. If you believe a child under 13 has sent me personal information, please email **laurensoorschot@icloud.com** and I will delete it.

---

## Changes to this policy

If I change this policy in a way that matters, I will update this page and the effective date at the top. For a significant change, I will also add a short note in the app or on this page.

---

## Contact

Laurens van Oorschot  
Tunbridge Wells, United Kingdom  
**laurensoorschot@icloud.com**

If you have a question about this policy or about your information, please email me.

[Support](support/)
