---
lang: nl
locale: nl_NL
title: "Privacybeleid voor Row Vault: PM5 Rowing"
description: "Privacybeleid voor Row Vault: PM5 Rowing — hoe de app omgaat met Concept2 PM5-trainingsgegevens, iCloud, Apple Gezondheid, het Concept2-logboek en diagnostiek."
---

[English](../) · Nederlands · [Français](../fr/) · [Deutsch](../de/)

# Privacybeleid voor Row Vault: PM5 Rowing

**Ingangsdatum: 19 december 2026**

Dit is het privacybeleid voor **Row Vault: PM5 Rowing** (“Row Vault”, “de app”), een app voor roeitraining en -analyse met de Concept2 PM5, voor Apple-apparaten.

Ik ben Laurens van Oorschot, een onafhankelijke ontwikkelaar uit Tunbridge Wells, Verenigd Koninkrijk. Ik heb Row Vault gebouwd en ik ben de verantwoordelijke (de “verwerkingsverantwoordelijke”) voor alle persoonsgegevens die ik in verband met de app verwerk.

Dit beleid legt uit wat de app met je gegevens doet, wat ik wel en niet kan zien, en welke rechten je hebt onder de UK GDPR. Is iets onduidelijk, mail me dan op **laurensoorschot@icloud.com**.

---

## De korte versie

Het meeste wat Row Vault doet, blijft op je eigen apparaten of in accounts die van jou zijn (je iCloud en, optioneel, je Concept2-logboek). Ik beheer zelf geen gebruikersaccounts voor de app, en ik kan je trainingen niet zien, tenzij je ervoor kiest mij een bestand met diagnostische gegevens te sturen.

Ik gebruik geen analytics, advertenties of tracking, en ik verkoop je gegevens niet.

---

## Gegevens die de app gebruikt

### Trainingsgegevens van je Concept2 PM5

Als je een Concept2 PM5-monitor verbindt, leest Row Vault via Bluetooth trainingsgegevens van de monitor. Die gegevens worden in de app op je apparaat gebruikt, zodat je je training kunt bekijken en analyseren.

Ik ontvang deze gegevens niet automatisch. Ze blijven op je apparaat, tenzij je ervoor kiest ze ergens anders naartoe te sturen (bijvoorbeeld naar je Concept2-logboek, naar Apple Gezondheid of in een bestand met diagnostische gegevens).

### Concept2-logboek (optioneel)

Je kunt je eigen Concept2-logboekaccount koppelen en trainingen vanuit Row Vault ernaartoe uploaden. Dit is optioneel. Je hoeft het logboek niet te gebruiken om de app te gebruiken, al wordt het sterk aanbevolen als je het meeste uit Row Vault wilt halen.

Als je ervoor kiest te koppelen, stuurt de app je naar Concept2 om in te loggen (OAuth). Je geeft de app toestemming om je logboekprofiel te lezen en trainingen toe te voegen of bij te werken (`user:read` en `results:write`). De app bewaart de toegangs- en vernieuwingstokens die de app nodig heeft in de Sleutelhanger (Keychain) op je apparaat, niet op een server van mij. Ik kan die tokens of je logboek niet zien.

Als je een training uploadt, ontvangt Concept2 de trainingsgegevens (bijvoorbeeld datum, afstand, tijd, tussentijden, slaggegevens, calorieën en hartslag als die is vastgelegd), plus wat technische metadata zoals het type app en apparaat, de PM5-firmware, het serienummer van de monitor en, waar van toepassing, een beschrijving van de hartslagband. De app leest ook je logboekprofiel, zodat de app kan laten zien dat je bent ingelogd (je logboek-gebruikers-id, naam of gebruikersnaam en vergelijkbare accountgegevens).

Die gegevens gaan naar Concept2, niet naar mij. Vanaf dat moment is Concept2 ervoor verantwoordelijk volgens haar eigen privacybeleid:

[https://www.concept2.com/privacy](https://www.concept2.com/privacy)

Je kunt het logboek op elk moment in de app ontkoppelen. Trainingen die al in je logboek staan, worden daardoor niet automatisch verwijderd; die moet je zelf beheren in je Concept2-account.

### Apple Watch, iPhone en iPad (via je iCloud)

Als je Row Vault gebruikt op een Apple Watch, iPhone en iPad, kan de app Watch-gegevens via de iPhone doorsturen naar de iPad met je eigen iCloud-account. Dit is de iCloud van Apple die voor jou werkt. Ik heb geen toegang tot die gegevens.

Hoe Apple met iCloud-gegevens omgaat, valt onder het privacybeleid van Apple en de instellingen van je Apple ID.

### Apple Gezondheid (HealthKit)

Als je dat toestaat, kan Row Vault je roeitrainingen naar Apple Gezondheid schrijven, inclusief afstand, actieve energie, hartslag, roeisnelheid en hartslagherstel, zodat ze naast je andere activiteiten verschijnen.

Op iPhone kan de app ook trainings- en hartslaggegevens uit Apple Gezondheid lezen, bijvoorbeeld om de hartslag uit HealthKit als reserve te gebruiken wanneer er geen meting van een borstband of Watch beschikbaar is. Dat gebeurt alleen met jouw toestemming, die je kunt wijzigen in Gezondheid of Instellingen op iOS, of door de koppeling met Apple Gezondheid in de app uit te zetten.

HealthKit-gegevens worden alleen gebruikt om de trainingsfuncties van de app voor jou aan te bieden, op je apparaten. Ze worden nooit gebruikt voor advertenties, marketing of datamining, en ze worden nooit verkocht of voor die doeleinden met derden gedeeld. Ik gebruik HealthKit-gegevens niet om je over apps of websites heen te volgen. Als je een training ook naar het Concept2-logboek uploadt, kan de hartslag die bij die training hoort in de logboekupload worden meegenomen, zoals hierboven beschreven.

### Diagnostische gegevens die je zelf naar ondersteuning stuurt

De app heeft een recorder voor trainingsdiagnostiek. Bij nieuwe installaties staat hij standaard aan, en je kunt hem op elk moment uitzetten in Instellingen. Zolang hij aan staat, schrijft hij een diagnostisch logbestand van technische gebeurtenissen van de app en, indien van toepassing, de Watch. Dat diagnostische logbestand blijft op je apparaat. Het wordt nooit automatisch geüpload, en ik ontvang het niet, tenzij je ervoor kiest het als bestand te exporteren en met mij te delen (bijvoorbeeld per e-mail) wanneer je hulp wilt.

Een bestand met diagnostische gegevens is een lijst van gebeurtenissen met tijdstempels. Het kan het volgende bevatten:

- versie van de app en het besturingssysteem
- technische gebeurtenissen over de Bluetooth-verbinding met de PM5, de verbinding met de Watch en het doorsturen via iCloud
- trainingsmetingen zoals afstand, tempo, slagfrequentie, watt en aantallen slagen
- hartslagwaarden en de bron van de hartslag (Watch, HealthKit, borstband of vergelijkbaar)
- trainings-id’s (interne id’s, niet je naam)
- het serienummer van de PM5-monitor en hardware-id’s van de hartslagband
- enkele ruwe monitor-/Bluetooth-framedetails (CSAFE) die voor foutopsporing worden gebruikt

Het is niet de bedoeling dat het je e-mailadres, je naam, je gebruikers-id van het Concept2-logboek of OAuth-tokens bevat. Omdat het vastleggen standaard aanstaat, kan een diagnostisch logbestand meerdere dagen aan trainingen beslaan, dus het kan een gedetailleerde geschiedenis van trainingen en hartslagen bevatten. Het blijft op je apparaat, tenzij je het deelt, en je kunt het op elk moment in de app verwijderen.

Ik zie een bestand met diagnostische gegevens alleen als je ervoor kiest het naar mij te sturen. Ik gebruik het alleen om je ondersteuningsverzoek te onderzoeken en te beantwoorden. Ik gebruik het niet voor advertenties, analytics of profilering, en ik verkoop het niet.

Ik verwijder ondersteuningsmails en diagnostische gegevens zodra het probleem is opgelost.

---

## Wat ik niet doe

- Ik toon geen advertenties en ik gebruik je gegevens niet voor marketing.
- Ik gebruik geen analytics of tracking (ook niet de advertentie-id) om je over apps of websites heen te volgen.
- Ik verplicht je niet om een account bij mij aan te maken, en ik beheer zelf geen gebruikersdatabase van Row Vault.
- Ik verkoop je gegevens niet.

---

## Wie verantwoordelijk is, en waarom ik gegevens verwerk

Voor gegevens die op je apparaten blijven, of die alleen in je iCloud staan, verzamel ik ze niet en ben ik er niet de verwerkingsverantwoordelijke van. Jij (en, waar van toepassing, Apple) hebt de controle over die gegevens.

Als je het Concept2-logboek koppelt, is Concept2 de verwerkingsverantwoordelijke voor de account- en trainingsgegevens die je daar uploadt, volgens haar eigen beleid.

Als je mij mailt of een bestand met diagnostische gegevens stuurt, ben ik de verwerkingsverantwoordelijke voor wat je stuurt. Ik verwerk het omdat je mij om hulp hebt gevraagd (je toestemming), en alleen voor dat doel.

Ik neem geen geautomatiseerde beslissingen over je, en ik deel ondersteuningsmails of diagnostische gegevens niet met derden voor hun eigen gebruik. Mijn e-mail- of apparaataanbieders kunnen een bericht opslaan als onderdeel van het leveren van gewone e-mail- of apparaatdiensten.

---

## Hoe lang gegevens worden bewaard

- **Op je apparaten:** dit bepaal je zelf. Als je de app verwijdert, worden de gegevens verwijderd die de app lokaal heeft opgeslagen, tenzij je ze ook ergens anders hebt bewaard (bijvoorbeeld in Gezondheid, iCloud of het logboek). Je kunt ook een opgeslagen diagnostisch logbestand in de app verwijderen.
- **Je iCloud en Concept2-logboek:** bewaard volgens het eigen beleid van Apple en Concept2 en je eigen instellingen, niet die van mij.
- **Diagnostische gegevens en ondersteuningsmails die je mij stuurt:** verwijderd zodra het probleem is opgelost.

---

## Je rechten (UK GDPR)

Als ik persoonsgegevens bewaar die je mij hebt gestuurd, kun je vragen om:

- inzage
- correctie
- verwijdering
- beperking van of bezwaar tegen mijn gebruik ervan
- een kopie ervan (overdraagbaarheid van gegevens)

Je hebt ook het recht om een klacht in te dienen bij de Britse Information Commissioner’s Office (ICO) via [https://ico.org.uk](https://ico.org.uk).

Om deze rechten uit te oefenen, mail je naar **laurensoorschot@icloud.com**. Mogelijk moet ik controleren of het verzoek echt van jou komt.

Voor trainingen en instellingen die alleen op je apparaat, in je iCloud of in je Concept2-logboek staan, is de meest directe manier om ze in te zien, te wijzigen of te verwijderen via de app of die accounts. Ik help je graag de juiste plek te vinden als je contact opneemt.

---

## Kinderen

Row Vault is niet gericht op kinderen onder de 13, en ik verzamel niet bewust persoonsgegevens van kinderen onder de 13. Als je denkt dat een kind onder de 13 mij persoonsgegevens heeft gestuurd, mail dan naar **laurensoorschot@icloud.com**, dan verwijder ik ze.

---

## Wijzigingen in dit beleid

Als ik dit beleid wijzig op een manier die ertoe doet, werk ik deze pagina en de ingangsdatum bovenaan bij. Bij een belangrijke wijziging plaats ik ook een korte melding in de app of op deze pagina.

---

## Contact

Laurens van Oorschot  
Tunbridge Wells, Verenigd Koninkrijk  
**laurensoorschot@icloud.com**

Heb je een vraag over dit beleid of over je gegevens, mail me dan gerust.

[Ondersteuning](support/)

Dit is een vertaling. Als deze afwijkt van de Engelse versie, geldt de [Engelse versie](../).
