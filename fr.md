---
layout: default
title: Politique de confidentialité de MyGymOn
permalink: /fr/
---

# Politique de confidentialité de MyGymOn

[Українська]({{ '/' | relative_url }}) · [English]({{ '/en/' | relative_url }}) · [Polski]({{ '/pl/' | relative_url }}) · [Deutsch]({{ '/de/' | relative_url }}) · [Español]({{ '/es/' | relative_url }}) · **Français** · [Português (Brasil)]({{ '/pt-br/' | relative_url }}) · [Türkçe]({{ '/tr/' | relative_url }}) · [Suppression du compte]({{ '/delete-account/' | relative_url }})

**Dernière mise à jour:** 18 décembre 2026  
**Développeur:** {{ site.developer }}  
**Contact pour les questions sur les données:** [{{ site.contact_email }}](mailto:{{ site.contact_email }})

Cette politique explique quelles données l'application Android MyGymOn (paquet `com.mygymon.app`) traite et ce que vous pouvez en faire.

## 1. En bref

- Vos séances, programmes, poids et profil sont **stockés uniquement sur votre téléphone**.
- La connexion avec Google n'est nécessaire **que pour les fonctions entre amis** (classement, demandes, encouragements). L'application fonctionne pleinement sans elle.
- La version gratuite affiche des **publicités Google AdMob** (jamais pendant une séance). L'abonnement **MyGymOn Pro** (mensuel ou annuel) les supprime. Nous demandons votre consentement lorsque la loi l'exige. Voir la section 5.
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
- **Identifiant publicitaire** : utilisé par Google AdMob pour diffuser et mesurer les publicités (version gratuite uniquement). Vous pouvez le réinitialiser ou le supprimer dans les réglages Android.

## 5. Publicité et consentement

La version gratuite affiche des publicités diffusées par **Google AdMob** : bannières sur les écrans de consultation (jamais pendant une séance), cartes natives dans l'Historique et la Progression, une vidéo récompensée facultative qui débloque certaines fonctions Pro pendant 24 heures, et une publicité plein écran pouvant apparaître après une séance terminée. L'abonnement **MyGymOn Pro** (mensuel ou annuel) supprime toutes les publicités.

Pour diffuser et mesurer les publicités, Google AdMob et ses partenaires peuvent collecter et traiter l'identifiant publicitaire de votre appareil, l'adresse IP (position approximative), des informations sur l'appareil et l'application, les interactions avec les annonces et des données de diagnostic. Nous ne donnons aux annonceurs aucun accès à vos séances, votre profil, votre poids ou les données de vos amis.

Dans l'EEE, au Royaume-Uni et en Suisse, ainsi que partout où la loi l'exige, nous demandons votre consentement via la User Messaging Platform de Google avant toute demande de publicité. Vous pouvez modifier votre choix à tout moment dans l'application (Paramètres → Confidentialité des annonces). Là où les lois des États américains s'appliquent, vous pouvez choisir de la même façon « Ne pas vendre ni partager mes données ». Vous pouvez aussi réinitialiser ou supprimer l'identifiant publicitaire, ou désactiver les annonces personnalisées, dans les réglages système d'Android. Base juridique (RGPD) : votre consentement (art. 6, par. 1, point a). Le contenu publicitaire est limité aux contenus adaptés à tous publics (PG ou inférieur).

## 6. Achats

Les abonnements MyGymOn Pro sont gérés par Google Play. Google traite les données de paiement ; nous ne les voyons pas. Nous recevons uniquement l'état de l'abonnement.

## 7. Conservation

Les données des amis sont conservées jusqu'à la suppression de votre compte. Ensuite, votre profil, pseudo, statistiques et liens d'amitié sont supprimés. Les encouragements que vous avez envoyés restent dans les profils des destinataires sans votre nom (seul un identifiant technique subsiste) et disparaissent lorsque le destinataire supprime son compte.

## 8. Vos droits

Vous pouvez demander une copie de vos données, les rectifier, supprimer votre compte, limiter le traitement ou vous y opposer, et déposer une réclamation auprès de l'autorité de protection des données de votre pays. Vous pouvez supprimer votre compte dans l'application ou par e-mail (voir [Suppression du compte]({{ '/delete-account/' | relative_url }})). Questions : [{{ site.contact_email }}](mailto:{{ site.contact_email }}).

## 9. Enfants

L'application n'est pas destinée aux enfants de moins de 16 ans et nous ne collectons pas sciemment leurs données.

## 10. Tiers

Google LLC (Firebase Authentication, Cloud Firestore, Google Play) traite les données selon ses propres conditions et sa politique de confidentialité. Google peut traiter des données dans l'UE et dans d'autres pays, notamment les États-Unis, sur la base de clauses contractuelles types. Google AdMob et la User Messaging Platform de Google traitent les données publicitaires et de consentement comme décrit à la section 5.

## 11. Modifications

Si cette politique change, nous mettrons à jour la date en haut de la page. Les changements importants seront signalés dans l'application.
