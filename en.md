---
layout: default
title: MyGymOn Privacy Policy
permalink: /en/
---

# MyGymOn Privacy Policy

[Українська]({{ '/' | relative_url }}) · **English** · [Polski]({{ '/pl/' | relative_url }}) · [Deutsch]({{ '/de/' | relative_url }}) · [Español]({{ '/es/' | relative_url }}) · [Français]({{ '/fr/' | relative_url }}) · [Português (Brasil)]({{ '/pt-br/' | relative_url }}) · [Türkçe]({{ '/tr/' | relative_url }}) · [Account deletion]({{ '/delete-account/' | relative_url }})

**Last updated:** 3 December 2026  
**Developer:** {{ site.developer }}  
**Contact for data questions:** [{{ site.contact_email }}](mailto:{{ site.contact_email }})

This policy explains what data the MyGymOn Android app (package `com.gymflow.app`) processes and what you can do with it.

## 1. Summary

- Your workouts, programs, weight and profile are **stored only on your phone**.
- Signing in with Google is needed **only for the friends features** (ranking, requests, cheers). The app works fully without it.
- The app contains **no ads** and no analytics or advertising SDKs. If that changes, we will update this policy before releasing such a version.
- We do not sell your data.

## 2. Data that stays on your device

Workouts, exercises, custom programs, profile (name, age, gender, height, weight, goal), settings, reminders and the backup files you create yourself. This data is not sent to us or to third parties. It is removed when you uninstall the app or clear its data. The in-app Coach runs on your device and your questions are not sent anywhere.

## 3. Friends data (only after Google sign-in)

If you sign in with Google, the app uses **Firebase Authentication** and **Cloud Firestore** (Google services). The following is processed:

- your Google account identifier, email address and name (held by Firebase Authentication), and a link to your profile picture if one exists;
- your unique handle (`@handle`) and display name;
- ranking statistics: level, XP, workout streak, longest streak, total workouts, number of achievements, weekly XP and weekly workout count, date of the last workout;
- friend requests and your friends list;
- cheers (one cheer per friend per week).

Your body weight, height, age, exercise history and notes are **not uploaded**. Sharing your streak can be switched off in the app.

Your statistics are visible to you and your **accepted friends**. Other users can only see your handle and display name if they know your handle, QR code or link. Search by handle can be switched off in settings.

Friends data is stored in Cloud Firestore in Europe (multi-region `eur3`). Data is encrypted in transit (TLS) and access is limited by database security rules.

Legal basis (GDPR): providing the feature you choose to use by signing in (Art. 6(1)(b)).

## 4. Permissions

- **Camera**: only to scan a friend's QR code. Images are not stored or uploaded.
- **Notifications**: local workout reminders only.
- **Vibration**: feedback during workouts and reminders.
- **Internet**: for the friends features and Google Play.

## 5. Purchases

MyGymOn Pro subscriptions are handled by Google Play. Google processes payment details; we do not see them. We only receive the subscription status.

## 6. Retention

Friends data is kept until you delete your account. After deletion your profile, handle, statistics and friend links are removed. Cheers you sent remain in recipients' profiles without your name (only a technical identifier remains) and disappear when the recipient deletes their account.

## 7. Your rights

You can request a copy of your data, correct it, delete your account, restrict or object to processing, and lodge a complaint with the data protection authority in your country. You can delete your account in the app or by email (see [Account deletion]({{ '/delete-account/' | relative_url }})). Questions: [{{ site.contact_email }}](mailto:{{ site.contact_email }}).

## 8. Children

The app is not intended for children under 16 and we do not knowingly collect their data.

## 9. Third parties

Google LLC (Firebase Authentication, Cloud Firestore, Google Play) processes data under its own terms and privacy policy. Google may process data in the EU and in other countries, including the US, under standard contractual clauses.

## 10. Changes

If this policy changes, we will update the date above. Significant changes will be shown in the app.
