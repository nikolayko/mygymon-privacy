---
layout: default
title: Politique de confidentialité de MyGymOn
permalink: /fr/
---

# Politique de confidentialité de MyGymOn

[Українська]({{ '/' | relative_url }}) · [English]({{ '/en/' | relative_url }}) · [Polski]({{ '/pl/' | relative_url }}) · [Deutsch]({{ '/de/' | relative_url }}) · [Español]({{ '/es/' | relative_url }}) · **Français** · [Português (Brasil)]({{ '/pt-br/' | relative_url }}) · [Türkçe]({{ '/tr/' | relative_url }}) · [Suppression du compte]({{ '/delete-account/' | relative_url }})

**Dernière mise à jour:** 3 décembre 2026  
**Développeur:** {{ site.developer }}  
**Contact pour les questions sur les données:** [{{ site.contact_email }}](mailto:{{ site.contact_email }})

Cette politique explique quelles données l'application Android MyGymOn (paquet `com.gymflow.app`) traite et ce que vous pouvez en faire.

## 1. En bref

- Vos séances, programmes, poids et profil sont **stockés uniquement sur votre téléphone**.
- La connexion avec Google n'est nécessaire **que pour les fonctions entre amis** (classement, demandes, encouragements). L'application fonctionne pleinement sans elle.
- L'application **ne contient aucune publicité** ni SDK d'analyse ou de publicité. Si cela change, nous mettrons à jour cette politique avant de publier une telle version.
- Nous ne vendons pas vos données.

## 2. Données qui restent sur l'appareil

Séances, exercices, programmes personnalisés, profil (prénom, âge, sexe, taille, poids, objectif), réglages, rappels et sauvegardes que vous créez vous-même. Ces données ne nous sont pas envoyées et ne sont pas transmises à des tiers. Elles sont supprimées lorsque vous désinstallez l'application ou effacez ses données. Le Coach de l'application fonctionne sur l'appareil et vos questions ne sont envoyées nulle part.

## 3. Données des amis (uniquement après connexion Google)

Si vous vous connectez avec Google, l'application utilise **Firebase Authentication** et **Cloud Firestore** (services Google). Sont traités :

- l'identifiant de votre compte Google, votre adresse e-mail et votre nom (conservés par Firebase Authentication), ainsi qu'un lien vers votre photo de profil s'il existe ;
- votre pseudo unique (`@handle`) et votre nom affiché ;
- les statistiques du classement : niveau, XP, série de séances, plus longue série, nombre total de séances, nombre de succès, XP et séances de la semaine, date de la dernière séance ;
- les demandes d'amis et votre liste d'amis ;
- les encouragements (un par ami et par semaine).

Votre poids, taille, âge, historique d'exercices et notes **ne sont pas envoyés**. L'affichage de votre série peut être désactivé dans l'application.

Vos statistiques sont visibles par vous et vos **amis acceptés**. Les autres utilisateurs ne voient votre pseudo et votre nom affiché que s'ils connaissent votre pseudo, votre QR code ou votre lien. La recherche par pseudo peut être désactivée dans les réglages.

Les données des amis sont stockées dans Cloud Firestore en Europe (multi-région `eur3`). Elles sont chiffrées en transit (TLS) et l'accès est limité par des règles de sécurité de la base de données.

Base juridique (RGPD) : fourniture de la fonction que vous choisissez en vous connectant (art. 6, par. 1, point b).

## 4. Autorisations

- **Appareil photo** : uniquement pour scanner le QR code d'un ami. Les images ne sont ni enregistrées ni envoyées.
- **Notifications** : uniquement des rappels de séance locaux.
- **Vibration** : retour haptique pendant les séances et les rappels.
- **Internet** : pour les fonctions entre amis et Google Play.

## 5. Achats

Les abonnements MyGymOn Pro sont gérés par Google Play. Google traite les données de paiement ; nous ne les voyons pas. Nous recevons uniquement l'état de l'abonnement.

## 6. Conservation

Les données des amis sont conservées jusqu'à la suppression de votre compte. Ensuite, votre profil, pseudo, statistiques et liens d'amitié sont supprimés. Les encouragements que vous avez envoyés restent dans les profils des destinataires sans votre nom (seul un identifiant technique subsiste) et disparaissent lorsque le destinataire supprime son compte.

## 7. Vos droits

Vous pouvez demander une copie de vos données, les rectifier, supprimer votre compte, limiter le traitement ou vous y opposer, et déposer une réclamation auprès de l'autorité de protection des données de votre pays. Vous pouvez supprimer votre compte dans l'application ou par e-mail (voir [Suppression du compte]({{ '/delete-account/' | relative_url }})). Questions : [{{ site.contact_email }}](mailto:{{ site.contact_email }}).

## 8. Enfants

L'application n'est pas destinée aux enfants de moins de 16 ans et nous ne collectons pas sciemment leurs données.

## 9. Tiers

Google LLC (Firebase Authentication, Cloud Firestore, Google Play) traite les données selon ses propres conditions et sa politique de confidentialité. Google peut traiter des données dans l'UE et dans d'autres pays, notamment les États-Unis, sur la base de clauses contractuelles types.

## 10. Modifications

Si cette politique change, nous mettrons à jour la date en haut de la page. Les changements importants seront signalés dans l'application.
