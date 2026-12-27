---
lang: fr
locale: fr_FR
title: "Politique de confidentialité de Row Vault: PM5 Rowing"
description: "Politique de confidentialité de Row Vault: PM5 Rowing — comment l’app traite les données Concept2 PM5, iCloud, Santé, le Concept2 Logbook et le diagnostic."
---

[English](../) · [Nederlands](../nl/) · Français · [Deutsch](../de/)

# Politique de confidentialité de Row Vault: PM5 Rowing

**Date d’entrée en vigueur : 19 décembre 2026**

Ceci est la politique de confidentialité de **Row Vault: PM5 Rowing** (« Row Vault », « l’app »), une app d’entraînement et d’analyse d’aviron pour le Concept2 PM5, destinée aux appareils Apple.

Je suis Laurens van Oorschot, développeur indépendant basé à Tunbridge Wells, au Royaume-Uni. J’ai créé Row Vault et je suis la personne responsable (le « responsable du traitement ») de toutes les données personnelles que je traite en lien avec l’app.

Cette politique explique ce que l’app fait de vos informations, ce que je peux voir et ce que je ne peux pas voir, ainsi que vos droits en vertu du UK GDPR. Si quelque chose n’est pas clair, écrivez-moi à **laurensoorschot@icloud.com**.

---

## En bref

La plupart de ce que fait Row Vault reste sur vos propres appareils, ou dans des comptes qui vous appartiennent (votre iCloud et, éventuellement, votre Concept2 Logbook). Je ne gère pas de comptes utilisateur qui me seraient propres pour l’app, et je ne peux pas voir vos entraînements, sauf si vous choisissez de m’envoyer un fichier de diagnostic.

Je n’utilise ni outils d’analyse (analytics), ni publicité, ni suivi (tracking), et je ne vends pas vos informations.

---

## Informations que l’app utilise

### Données d’entraînement de votre Concept2 PM5

Lorsque vous connectez un moniteur Concept2 PM5, Row Vault en lit les données d’entraînement par Bluetooth. Ces données sont utilisées dans l’app sur votre appareil pour que vous puissiez consulter et analyser votre entraînement.

Je ne reçois pas ces données automatiquement. Elles restent sur votre appareil, sauf si vous choisissez de les envoyer ailleurs (par exemple vers votre Concept2 Logbook, vers Santé ou dans un fichier de diagnostic).

### Concept2 Logbook (facultatif)

Vous pouvez connecter votre propre compte Concept2 Logbook et y envoyer des entraînements depuis Row Vault. C’est facultatif. Vous n’avez pas besoin d’utiliser le Logbook pour utiliser l’app, même si c’est fortement recommandé si vous voulez tirer le meilleur parti de Row Vault.

Si vous choisissez d’associer votre compte, l’app vous redirige vers Concept2 pour la connexion (OAuth). Vous autorisez l’app à lire votre profil Logbook et à ajouter ou mettre à jour des entraînements (`user:read` et `results:write`). L’app conserve les jetons d’accès et d’actualisation dont elle a besoin dans le trousseau (Keychain) de votre appareil, et non sur un serveur qui m’appartiendrait. Je ne peux voir ni ces jetons ni votre Logbook.

Lorsque vous envoyez un entraînement, Concept2 reçoit les détails de l’entraînement (par exemple la date, la distance, le temps, les temps de passage, les données de coups, les calories et la fréquence cardiaque si elle a été enregistrée), ainsi que certaines métadonnées techniques comme le type d’app et d’appareil, le firmware du PM5, le numéro de série du moniteur et, le cas échéant, une description de la ceinture de fréquence cardiaque. L’app lit aussi votre profil Logbook afin de pouvoir indiquer que vous êtes connecté (votre identifiant utilisateur Logbook, votre nom ou nom d’utilisateur, et des informations de compte similaires).

Ces informations sont envoyées à Concept2, pas à moi. À partir de ce moment, Concept2 en est responsable selon sa propre politique de confidentialité :

[https://www.concept2.com/privacy](https://www.concept2.com/privacy)

Vous pouvez déconnecter le Logbook dans l’app à tout moment. Cela ne supprimera pas automatiquement les entraînements déjà présents dans votre Logbook ; vous devrez les gérer dans votre compte Concept2.

### Apple Watch, iPhone et iPad (via votre iCloud)

Si vous utilisez Row Vault sur une Apple Watch, un iPhone et un iPad, l’app peut relayer les données de la Watch via l’iPhone vers l’iPad en utilisant votre propre compte iCloud. C’est l’iCloud d’Apple qui agit pour vous. Je ne peux pas accéder à ces données.

La façon dont Apple traite les données iCloud est régie par la politique de confidentialité d’Apple et par les réglages de votre identifiant Apple.

### Santé (HealthKit)

Si vous l’autorisez, Row Vault peut enregistrer vos entraînements d’aviron dans Santé, y compris la distance, l’énergie active, la fréquence cardiaque, la vitesse d’aviron et la récupération de la fréquence cardiaque, afin qu’ils apparaissent à côté de vos autres activités.

Sur iPhone, l’app peut aussi lire les données d’entraînement et de fréquence cardiaque dans Santé, par exemple pour utiliser la fréquence cardiaque de HealthKit comme solution de repli lorsqu’aucune mesure de ceinture pectorale ou de Watch n’est disponible. Cela se produit uniquement avec votre autorisation, que vous pouvez modifier dans Santé ou Réglages sur iOS, ou en désactivant l’intégration de Santé dans l’app.

Les données HealthKit sont utilisées uniquement pour vous fournir les fonctions d’entraînement de l’app, sur vos appareils. Elles ne sont jamais utilisées à des fins de publicité, de marketing ou d’exploration de données, et elles ne sont jamais vendues ni partagées avec des tiers à ces fins. Je n’utilise pas les données HealthKit pour vous suivre d’une app ou d’un site web à l’autre. Si vous envoyez aussi un entraînement vers le Concept2 Logbook, la fréquence cardiaque qui fait partie de cet entraînement peut être incluse dans l’envoi vers le Logbook, comme décrit ci-dessus.

### Données de diagnostic que vous choisissez d’envoyer à l’assistance

L’app dispose d’un enregistreur de diagnostic des entraînements. Sur les nouvelles installations, il est activé par défaut, et vous pouvez le désactiver à tout moment dans Réglages. Lorsqu’il est activé, il écrit un journal des événements techniques de l’app et, le cas échéant, de la Watch. Ce journal reste sur votre appareil. Il n’est jamais envoyé automatiquement, et je ne le reçois que si vous choisissez de l’exporter sous forme de fichier et de le partager avec moi (par exemple par e-mail) lorsque vous souhaitez obtenir de l’aide.

Un fichier de diagnostic est une liste d’événements horodatés. Il peut contenir :

- la version de l’app et du système d’exploitation
- des événements techniques concernant le Bluetooth du PM5, la connectivité de la Watch et le relais iCloud
- des mesures d’entraînement comme la distance, l’allure, la cadence, les watts et le nombre de coups
- des valeurs de fréquence cardiaque et la source de la fréquence cardiaque (Watch, HealthKit, ceinture pectorale ou similaire)
- des identifiants de séance et d’entraînement (identifiants internes, pas votre nom)
- le numéro de série du moniteur PM5 et les identifiants matériels de la ceinture de fréquence cardiaque
- certains détails bruts des trames moniteur/Bluetooth (CSAFE) utilisés pour le débogage

Il n’est pas censé contenir votre adresse e-mail, votre nom, votre identifiant utilisateur Concept2 Logbook ni les jetons OAuth. Comme l’enregistrement est activé par défaut, un journal peut couvrir plusieurs jours de séances ; il peut donc contenir un historique détaillé des entraînements et des fréquences cardiaques. Il reste sur votre appareil, sauf si vous le partagez, et vous pouvez le supprimer dans l’app à tout moment.

Je ne vois un fichier de diagnostic que si vous choisissez de me l’envoyer. Je l’utilise uniquement pour examiner votre demande d’assistance et y répondre. Je ne l’utilise pas à des fins de publicité, d’analyse ou de profilage, et je ne le vends pas.

Je supprime les e-mails d’assistance et les données de diagnostic une fois le problème résolu.

---

## Ce que je ne fais pas

- Je n’affiche pas de publicités et je n’utilise pas vos informations à des fins de marketing.
- Je n’utilise ni outils d’analyse ni suivi (y compris l’identifiant publicitaire) pour vous suivre d’une app ou d’un site web à l’autre.
- Je ne vous oblige pas à créer un compte chez moi, et je ne gère pas de base de données d’utilisateurs de Row Vault qui me serait propre.
- Je ne vends pas vos informations.

---

## Qui est responsable, et pourquoi je traite des données

Pour les informations qui restent sur vos appareils, ou qui se trouvent uniquement dans votre iCloud, je ne les collecte pas et je n’en suis pas le responsable du traitement. C’est vous (et, le cas échéant, Apple) qui contrôlez ces informations.

Si vous connectez le Concept2 Logbook, Concept2 est le responsable du traitement des données de compte et d’entraînement que vous y envoyez, selon sa propre politique.

Si vous m’envoyez un e-mail ou un fichier de diagnostic, je suis le responsable du traitement de ce que vous envoyez. Je le traite parce que vous m’avez demandé de l’aide (votre consentement), et uniquement à cette fin.

Je ne prends pas de décisions automatisées vous concernant, et je ne partage pas les e-mails d’assistance ni les données de diagnostic avec des tiers pour leur propre usage. Mes fournisseurs de messagerie ou d’appareils peuvent conserver un message dans le cadre de la fourniture de services ordinaires de messagerie ou d’appareils.

---

## Durée de conservation des informations

- **Sur vos appareils :** c’est vous qui décidez. La suppression de l’app supprimera les données que l’app a stockées localement, sauf si vous les avez aussi enregistrées ailleurs (par exemple dans Santé, iCloud ou le Logbook). Vous pouvez aussi supprimer un journal de diagnostic enregistré dans l’app.
- **Votre iCloud et votre Concept2 Logbook :** conservés selon les politiques propres à Apple et à Concept2 et selon vos réglages, pas les miens.
- **Données de diagnostic et e-mails d’assistance que vous m’envoyez :** supprimés une fois le problème résolu.

---

## Vos droits (UK GDPR)

Si je détiens des données personnelles que vous m’avez envoyées, vous pouvez demander à :

- y accéder
- les corriger
- les supprimer
- en limiter l’utilisation ou vous opposer à mon utilisation de ces données
- en recevoir une copie (portabilité des données)

Vous avez également le droit de déposer une plainte auprès de l’Information Commissioner’s Office (ICO) du Royaume-Uni, à l’adresse [https://ico.org.uk](https://ico.org.uk).

Pour exercer ces droits, écrivez à **laurensoorschot@icloud.com**. Je devrai peut-être vérifier que la demande vient bien de vous.

Pour les entraînements et les réglages qui existent uniquement sur votre appareil, dans votre iCloud ou dans votre Concept2 Logbook, le moyen le plus direct d’y accéder, de les modifier ou de les supprimer est de passer par l’app ou par ces comptes. Je serai heureux de vous aider à trouver le bon endroit si vous me contactez.

---

## Enfants

Row Vault ne s’adresse pas aux enfants de moins de 13 ans, et je ne collecte pas sciemment de données personnelles auprès d’enfants de moins de 13 ans. Si vous pensez qu’un enfant de moins de 13 ans m’a envoyé des informations personnelles, écrivez à **laurensoorschot@icloud.com** et je les supprimerai.

---

## Modifications de cette politique

Si je modifie cette politique d’une manière qui a de l’importance, je mettrai à jour cette page et la date d’entrée en vigueur en haut de la page. Pour une modification importante, j’ajouterai aussi une courte note dans l’app ou sur cette page.

---

## Contact

Laurens van Oorschot  
Tunbridge Wells, Royaume-Uni  
**laurensoorschot@icloud.com**

Si vous avez une question sur cette politique ou sur vos informations, n’hésitez pas à m’écrire.

[Assistance](support/)

Ceci est une traduction. Si elle diffère de la version anglaise, c’est la [version anglaise](../) qui s’applique.
