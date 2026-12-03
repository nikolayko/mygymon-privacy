---
layout: default
title: Datenschutzerklärung MyGymOn
permalink: /de/
---

# Datenschutzerklärung MyGymOn

[Українська]({{ '/' | relative_url }}) · [English]({{ '/en/' | relative_url }}) · [Polski]({{ '/pl/' | relative_url }}) · **Deutsch** · [Español]({{ '/es/' | relative_url }}) · [Français]({{ '/fr/' | relative_url }}) · [Português (Brasil)]({{ '/pt-br/' | relative_url }}) · [Türkçe]({{ '/tr/' | relative_url }}) · [Konto löschen]({{ '/delete-account/' | relative_url }})

**Zuletzt aktualisiert:** 3. Dezember 2026  
**Entwickler:** {{ site.developer }}  
**Kontakt bei Datenschutzfragen:** [{{ site.contact_email }}](mailto:{{ site.contact_email }})

Diese Erklärung beschreibt, welche Daten die Android-App MyGymOn (Paket `com.gymflow.app`) verarbeitet und was du damit tun kannst.

## 1. Kurzfassung

- Deine Workouts, Programme, dein Gewicht und dein Profil werden **nur auf deinem Handy gespeichert**.
- Die Anmeldung mit Google ist **nur für die Freunde-Funktionen** nötig (Ranking, Anfragen, Anfeuern). Ohne sie funktioniert die App vollständig.
- Die App enthält **keine Werbung** und keine Analyse- oder Werbe-SDKs. Sollte sich das ändern, aktualisieren wir diese Erklärung vor der Veröffentlichung einer solchen Version.
- Wir verkaufen deine Daten nicht.

## 2. Daten, die auf dem Gerät bleiben

Workouts, Übungen, eigene Programme, Profil (Name, Alter, Geschlecht, Größe, Gewicht, Ziel), Einstellungen, Erinnerungen und die Sicherungsdateien, die du selbst erstellst. Diese Daten werden weder an uns noch an Dritte gesendet. Sie werden entfernt, wenn du die App deinstallierst oder ihre Daten löschst. Der Coach in der App läuft auf deinem Gerät, deine Fragen werden nirgendwohin gesendet.

## 3. Freunde-Daten (nur nach Google-Anmeldung)

Wenn du dich mit Google anmeldest, nutzt die App **Firebase Authentication** und **Cloud Firestore** (Google-Dienste). Verarbeitet werden:

- deine Google-Konto-ID, E-Mail-Adresse und dein Name (gespeichert von Firebase Authentication) sowie ein Link zu deinem Profilbild, falls vorhanden;
- dein eindeutiger Nutzername (`@handle`) und dein Anzeigename;
- Ranking-Statistiken: Level, XP, Workout-Serie, längste Serie, Gesamtzahl der Workouts, Anzahl der Erfolge, XP und Workouts der aktuellen Woche, Datum des letzten Workouts;
- Freundschaftsanfragen und deine Freundesliste;
- Anfeuerungen (eine pro Freund und Woche).

Dein Körpergewicht, deine Größe, dein Alter, dein Übungsverlauf und deine Notizen werden **nicht hochgeladen**. Das Teilen deiner Serie kannst du in der App ausschalten.

Deine Statistiken sehen du und deine **bestätigten Freunde**. Andere Nutzer sehen nur deinen Nutzernamen und Anzeigenamen, wenn sie deinen Nutzernamen, QR-Code oder Link kennen. Die Suche nach Nutzernamen kannst du in den Einstellungen ausschalten.

Freunde-Daten werden in Cloud Firestore in Europa (Multi-Region `eur3`) gespeichert. Die Übertragung ist verschlüsselt (TLS), der Zugriff wird durch Sicherheitsregeln der Datenbank beschränkt.

Rechtsgrundlage (DSGVO): Bereitstellung der Funktion, die du mit der Anmeldung nutzt (Art. 6 Abs. 1 lit. b).

## 4. Berechtigungen

- **Kamera**: nur zum Scannen des QR-Codes eines Freundes. Bilder werden weder gespeichert noch hochgeladen.
- **Benachrichtigungen**: nur lokale Trainingserinnerungen.
- **Vibration**: Rückmeldung bei Workouts und Erinnerungen.
- **Internet**: für die Freunde-Funktionen und Google Play.

## 5. Käufe

MyGymOn-Pro-Abos werden über Google Play abgewickelt. Zahlungsdaten verarbeitet Google, wir sehen sie nicht. Wir erhalten nur den Abostatus.

## 6. Speicherdauer

Freunde-Daten werden gespeichert, bis du dein Konto löschst. Danach werden Profil, Nutzername, Statistiken und Freundesverbindungen entfernt. Von dir gesendete Anfeuerungen bleiben ohne deinen Namen in den Profilen der Empfänger (nur eine technische Kennung bleibt) und verschwinden, wenn der Empfänger sein Konto löscht.

## 7. Deine Rechte

Du kannst eine Kopie deiner Daten verlangen, sie berichtigen, dein Konto löschen, die Verarbeitung einschränken oder ihr widersprechen und dich bei der Datenschutzbehörde deines Landes beschweren. Das Konto kannst du in der App oder per E-Mail löschen (siehe [Konto löschen]({{ '/delete-account/' | relative_url }})). Fragen: [{{ site.contact_email }}](mailto:{{ site.contact_email }}).

## 8. Kinder

Die App richtet sich nicht an Kinder unter 16 Jahren, und wir erheben wissentlich keine Daten von ihnen.

## 9. Dritte

Google LLC (Firebase Authentication, Cloud Firestore, Google Play) verarbeitet Daten nach eigenen Bedingungen und Datenschutzbestimmungen. Google kann Daten in der EU und in anderen Ländern, einschließlich der USA, auf Grundlage von Standardvertragsklauseln verarbeiten.

## 10. Änderungen

Ändert sich diese Erklärung, aktualisieren wir das Datum oben. Wesentliche Änderungen werden in der App angezeigt.
