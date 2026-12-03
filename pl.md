---
layout: default
title: Polityka prywatności MyGymOn
permalink: /pl/
---

# Polityka prywatności MyGymOn

[Українська]({{ '/' | relative_url }}) · [English]({{ '/en/' | relative_url }}) · **Polski** · [Deutsch]({{ '/de/' | relative_url }}) · [Español]({{ '/es/' | relative_url }}) · [Français]({{ '/fr/' | relative_url }}) · [Português (Brasil)]({{ '/pt-br/' | relative_url }}) · [Türkçe]({{ '/tr/' | relative_url }}) · [Usuwanie konta]({{ '/delete-account/' | relative_url }})

**Ostatnia aktualizacja:** 3 grudnia 2026  
**Deweloper:** {{ site.developer }}  
**Kontakt w sprawie danych:** [{{ site.contact_email }}](mailto:{{ site.contact_email }})

Ta polityka opisuje, jakie dane przetwarza aplikacja MyGymOn na Androida (pakiet `com.gymflow.app`) i co możesz z nimi zrobić.

## 1. W skrócie

- Twoje treningi, programy, waga i profil są **przechowywane wyłącznie na Twoim telefonie**.
- Logowanie przez Google jest potrzebne **tylko do funkcji znajomych** (ranking, zaproszenia, pochwały). Bez niego aplikacja działa w pełni.
- Aplikacja **nie zawiera reklam** ani SDK analitycznych czy reklamowych. Jeśli to się zmieni, zaktualizujemy tę politykę przed wydaniem takiej wersji.
- Nie sprzedajemy Twoich danych.

## 2. Dane, które zostają na urządzeniu

Treningi, ćwiczenia, własne programy, profil (imię, wiek, płeć, wzrost, waga, cel), ustawienia, przypomnienia i pliki kopii zapasowych tworzone przez Ciebie. Te dane nie są wysyłane do nas ani do osób trzecich. Są usuwane, gdy odinstalujesz aplikację lub wyczyścisz jej dane. Trener w aplikacji działa na urządzeniu, a Twoje pytania nigdzie nie są wysyłane.

## 3. Dane znajomych (tylko po zalogowaniu przez Google)

Jeśli zalogujesz się przez Google, aplikacja korzysta z **Firebase Authentication** i **Cloud Firestore** (usługi Google). Przetwarzane są:

- identyfikator konta Google, adres e-mail i imię (przechowuje je Firebase Authentication) oraz link do zdjęcia profilowego, jeśli istnieje;
- Twój unikalny nick (`@handle`) i wyświetlana nazwa;
- statystyki rankingu: poziom, XP, seria treningów, najdłuższa seria, łączna liczba treningów, liczba osiągnięć, XP i liczba treningów w tym tygodniu, data ostatniego treningu;
- zaproszenia do znajomych i lista znajomych;
- pochwały (jedna pochwała od znajomego tygodniowo).

Twoja waga, wzrost, wiek, historia ćwiczeń i notatki **nie są wysyłane**. Pokazywanie serii treningów można wyłączyć w aplikacji.

Statystyki widzisz Ty i Twoi **zaakceptowani znajomi**. Inni użytkownicy zobaczą tylko Twój nick i wyświetlaną nazwę, jeśli znają Twój nick, kod QR lub link. Wyszukiwanie po nicku można wyłączyć w ustawieniach.

Dane znajomych są przechowywane w Cloud Firestore w Europie (multi-region `eur3`). Dane są szyfrowane podczas przesyłania (TLS), a dostęp ogranicza reguły bezpieczeństwa bazy danych.

Podstawa prawna (RODO): świadczenie funkcji, którą wybierasz, logując się (art. 6 ust. 1 lit. b).

## 4. Uprawnienia

- **Aparat**: tylko do skanowania kodu QR znajomego. Obrazy nie są zapisywane ani wysyłane.
- **Powiadomienia**: wyłącznie lokalne przypomnienia o treningu.
- **Wibracje**: sygnał podczas treningu i przypomnień.
- **Internet**: dla funkcji znajomych i Google Play.

## 5. Zakupy

Subskrypcje MyGymOn Pro obsługuje Google Play. Dane płatnicze przetwarza Google, my ich nie widzimy. Otrzymujemy wyłącznie status subskrypcji.

## 6. Przechowywanie

Dane znajomych są przechowywane do momentu usunięcia konta. Po usunięciu konta Twój profil, nick, statystyki i powiązania ze znajomymi są usuwane. Pochwały, które wysłałeś(-aś), pozostają w profilach odbiorców bez Twojego imienia (zostaje tylko identyfikator techniczny) i znikają, gdy odbiorca usunie konto.

## 7. Twoje prawa

Możesz zażądać kopii danych, poprawić je, usunąć konto, ograniczyć przetwarzanie lub sprzeciwić się mu oraz złożyć skargę do organu ochrony danych w swoim kraju. Konto możesz usunąć w aplikacji lub e-mailem (zob. [Usuwanie konta]({{ '/delete-account/' | relative_url }})). Pytania: [{{ site.contact_email }}](mailto:{{ site.contact_email }}).

## 8. Dzieci

Aplikacja nie jest przeznaczona dla dzieci poniżej 16 lat i świadomie nie zbieramy ich danych.

## 9. Podmioty trzecie

Google LLC (Firebase Authentication, Cloud Firestore, Google Play) przetwarza dane zgodnie z własnymi warunkami i polityką prywatności. Google może przetwarzać dane w UE i innych krajach, w tym w USA, na podstawie standardowych klauzul umownych.

## 10. Zmiany

Jeśli polityka się zmieni, zaktualizujemy datę na górze strony. Istotne zmiany zostaną pokazane w aplikacji.
