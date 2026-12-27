---
lang: de
locale: de_DE
title: "Datenschutzrichtlinie für Row Vault: PM5 Rowing"
description: "Datenschutzrichtlinie für Row Vault: PM5 Rowing — wie die App mit Concept2 PM5-Trainingsdaten, iCloud, Apple Health, dem Concept2 Logbook und Diagnosedaten umgeht."
---

[English](../) · [Nederlands](../nl/) · [Français](../fr/) · Deutsch

# Datenschutzrichtlinie für Row Vault: PM5 Rowing

**Gültig ab: 19. Dezember 2026**

Dies ist die Datenschutzrichtlinie für **Row Vault: PM5 Rowing** („Row Vault“, „die App“), eine App für Rudertraining und -analyse mit dem Concept2 PM5 für Apple-Geräte.

Ich bin Laurens van Oorschot, ein Einzelentwickler aus Tunbridge Wells, Vereinigtes Königreich. Ich habe Row Vault entwickelt und bin die verantwortliche Person (der „Verantwortliche“) für alle personenbezogenen Daten, die ich im Zusammenhang mit der App verarbeite.

Diese Richtlinie erklärt, was die App mit deinen Informationen macht, was ich sehen kann und was nicht, und welche Rechte du nach der UK GDPR hast. Wenn etwas unklar ist, schreib mir eine E-Mail an **laurensoorschot@icloud.com**.

---

## Die Kurzfassung

Das meiste, was Row Vault tut, bleibt auf deinen eigenen Geräten oder in Konten, die dir gehören (deine iCloud und optional dein Concept2 Logbook). Ich betreibe für die App keine eigenen Benutzerkonten, und ich kann deine Trainingseinheiten nicht sehen, es sei denn, du entscheidest dich, mir eine Diagnosedatei zu senden.

Ich verwende keine Analysewerkzeuge (Analytics), keine Werbung und kein Tracking, und ich verkaufe deine Informationen nicht.

---

## Informationen, die die App verwendet

### Trainingsdaten von deinem Concept2 PM5

Wenn du einen Concept2 PM5-Monitor verbindest, liest Row Vault über Bluetooth Trainingsdaten von ihm. Diese Daten werden in der App auf deinem Gerät verwendet, damit du dein Training ansehen und analysieren kannst.

Ich erhalte diese Daten nicht automatisch. Sie bleiben auf deinem Gerät, es sei denn, du entscheidest dich, sie woandershin zu senden (zum Beispiel an dein Concept2 Logbook, an Apple Health oder in einer Diagnosedatei).

### Concept2 Logbook (optional)

Du kannst dein eigenes Concept2 Logbook-Konto verbinden und Trainingseinheiten aus Row Vault dorthin hochladen. Das ist optional. Du musst das Logbook nicht verwenden, um die App zu nutzen, es ist aber sehr zu empfehlen, wenn du das Beste aus Row Vault herausholen möchtest.

Wenn du dich für eine Verbindung entscheidest, leitet dich die App zur Anmeldung an Concept2 weiter (OAuth). Du erteilst der App die Berechtigung, dein Logbook-Profil zu lesen und Trainingseinheiten hinzuzufügen oder zu aktualisieren (`user:read` und `results:write`). Die App speichert die Zugriffs- und Aktualisierungstoken, die sie benötigt, im Schlüsselbund (Keychain) auf deinem Gerät, nicht auf einem Server von mir. Ich kann weder diese Token noch dein Logbook sehen.

Wenn du eine Trainingseinheit hochlädst, erhält Concept2 die Trainingsdetails (zum Beispiel Datum, Distanz, Zeit, Splits, Schlagdaten, Kalorien und Herzfrequenz, falls sie aufgezeichnet wurde) sowie einige technische Metadaten wie den App- und Gerätetyp, die PM5-Firmware, die Seriennummer des Monitors und, falls relevant, eine Beschreibung des Herzfrequenzgurts. Die App liest außerdem dein Logbook-Profil, damit sie anzeigen kann, dass du angemeldet bist (deine Logbook-Benutzer-ID, deinen Namen oder Benutzernamen und ähnliche Kontodetails).

Diese Informationen gehen an Concept2, nicht an mich. Ab diesem Zeitpunkt ist Concept2 gemäß seiner eigenen Datenschutzrichtlinie dafür verantwortlich:

[https://www.concept2.com/privacy](https://www.concept2.com/privacy)

Du kannst die Verknüpfung mit dem Logbook jederzeit in der App aufheben. Dadurch werden Trainingseinheiten, die sich bereits in deinem Logbook befinden, nicht automatisch gelöscht; diese müsstest du in deinem Concept2-Konto verwalten.

### Apple Watch, iPhone und iPad (über deine iCloud)

Wenn du Row Vault auf einer Apple Watch, einem iPhone und einem iPad verwendest, kann die App Watch-Daten über das iPhone an das iPad weiterleiten, und zwar über dein eigenes iCloud-Konto. Dabei handelt es sich um Apples iCloud, die für dich arbeitet. Ich kann auf diese Daten nicht zugreifen.

Wie Apple mit iCloud-Daten umgeht, regeln die Datenschutzrichtlinie von Apple und die Einstellungen deiner Apple-ID.

### Apple Health (HealthKit)

Wenn du es erlaubst, kann Row Vault deine Rudertrainingseinheiten in Apple Health schreiben, einschließlich Distanz, Aktivitätsenergie, Herzfrequenz, Rudergeschwindigkeit und Herzfrequenzerholung, damit sie neben deinen anderen Aktivitäten erscheinen.

Auf dem iPhone kann die App auch Trainings- und Herzfrequenzdaten aus Apple Health lesen, zum Beispiel um die Herzfrequenz aus HealthKit als Ausweichlösung zu verwenden, wenn keine Messung eines Brustgurts oder der Watch verfügbar ist. Das geschieht nur mit deiner Erlaubnis, die du in der Health-App oder in den Einstellungen von iOS ändern kannst, oder indem du die Apple Health-Integration in der App ausschaltest.

HealthKit-Daten werden nur verwendet, um dir die Trainingsfunktionen der App bereitzustellen, auf deinen Geräten. Sie werden niemals für Werbung, Marketing oder Data-Mining verwendet und niemals verkauft oder für diese Zwecke an Dritte weitergegeben. Ich verwende HealthKit-Daten nicht, um dich über Apps oder Websites hinweg zu verfolgen. Wenn du eine Trainingseinheit auch in das Concept2 Logbook hochlädst, kann die Herzfrequenz, die Teil dieser Trainingseinheit ist, im Logbook-Upload enthalten sein, wie oben beschrieben.

### Diagnosedaten, die du selbst an den Support sendest

Die App kann Trainingsdiagnosedaten aufzeichnen. Bei neuen Installationen ist die Aufzeichnung standardmäßig eingeschaltet, und du kannst sie jederzeit in den Einstellungen ausschalten. Solange sie eingeschaltet ist, schreibt die App ein Protokoll technischer Ereignisse der App und, falls zutreffend, der Watch. Dieses Protokoll bleibt auf deinem Gerät. Es wird nie automatisch hochgeladen, und ich erhalte es nicht, es sei denn, du entscheidest dich, es als Datei zu exportieren und mit mir zu teilen (zum Beispiel per E-Mail), wenn du Hilfe möchtest.

Eine Diagnosedatei ist eine mit Zeitstempeln versehene Liste von Ereignissen. Sie kann Folgendes enthalten:

- Version der App und des Betriebssystems
- technische Ereignisse zu PM5-Bluetooth, Watch-Konnektivität und iCloud-Weiterleitung
- Trainingswerte wie Distanz, Tempo, Schlagfrequenz, Watt und Schlagzahlen
- Herzfrequenzwerte und die Quelle der Herzfrequenz (Watch, HealthKit, Brustgurt oder ähnlich)
- Sitzungs- und Trainingskennungen (interne IDs, nicht dein Name)
- die Seriennummer des PM5-Monitors und Hardwarekennungen des Herzfrequenzgurts
- einige Rohdaten von Monitor-/Bluetooth-Frames (CSAFE), die zur Fehlersuche verwendet werden

Sie soll weder deine E-Mail-Adresse noch deinen Namen, deine Concept2 Logbook-Benutzer-ID oder OAuth-Token enthalten. Weil die Aufzeichnung standardmäßig eingeschaltet ist, kann ein Protokoll mehrere Tage an Sitzungen umfassen, sodass es einen detaillierten Verlauf von Trainingseinheiten und Herzfrequenzen enthalten kann. Es bleibt auf deinem Gerät, es sei denn, du teilst es, und du kannst es jederzeit in der App löschen.

Ich sehe eine Diagnosedatei nur, wenn du dich entscheidest, sie mir zu senden. Ich verwende sie nur, um deine Supportanfrage zu untersuchen und zu beantworten. Ich verwende sie nicht für Werbung, Analysen oder Profiling, und ich verkaufe sie nicht.

Ich lösche Support-E-Mails und Diagnosedaten, sobald das Problem gelöst ist.

---

## Was ich nicht tue

- Ich zeige keine Werbung und verwende deine Informationen nicht für Marketing.
- Ich verwende keine Analysen oder Tracking (einschließlich der Werbe-ID), um dir über Apps oder Websites hinweg zu folgen.
- Ich verlange nicht, dass du ein Konto bei mir erstellst, und ich betreibe keine eigene Benutzerdatenbank für Row Vault.
- Ich verkaufe deine Informationen nicht.

---

## Wer verantwortlich ist und warum ich Daten verarbeite

Für Informationen, die auf deinen Geräten bleiben oder sich nur in deiner iCloud befinden, erhebe ich sie nicht und bin nicht ihr Verantwortlicher. Du (und, falls relevant, Apple) hast die Kontrolle über diese Informationen.

Wenn du das Concept2 Logbook verbindest, ist Concept2 der Verantwortliche für die Konto- und Trainingsdaten, die du dorthin hochlädst, gemäß seiner eigenen Richtlinie.

Wenn du mir eine E-Mail schreibst oder eine Diagnosedatei sendest, bin ich der Verantwortliche für das, was du sendest. Ich verarbeite es, weil du mich um Hilfe gebeten hast (deine Einwilligung), und nur zu diesem Zweck.

Ich treffe keine automatisierten Entscheidungen über dich und gebe Support-E-Mails oder Diagnosedaten nicht an Dritte für deren eigene Zwecke weiter. Meine E-Mail- oder Geräteanbieter können eine Nachricht im Rahmen der Bereitstellung gewöhnlicher E-Mail- oder Gerätedienste speichern.

---

## Wie lange Informationen aufbewahrt werden

- **Auf deinen Geräten:** Das bestimmst du. Wenn du die App löschst, werden die Daten entfernt, die die App lokal gespeichert hat, es sei denn, du hast sie auch woanders gesichert (zum Beispiel in Apple Health, iCloud oder im Logbook). Du kannst auch ein gespeichertes Diagnoseprotokoll in der App löschen.
- **Deine iCloud und dein Concept2 Logbook:** werden gemäß den eigenen Richtlinien von Apple und Concept2 und deinen Einstellungen aufbewahrt, nicht meinen.
- **Diagnosedaten und Support-E-Mails, die du mir sendest:** werden gelöscht, sobald das Problem gelöst ist.

---

## Deine Rechte (UK GDPR)

Wenn ich personenbezogene Daten gespeichert habe, die du mir gesendet hast, kannst du Folgendes verlangen:

- Auskunft darüber
- Berichtigung
- Löschung
- Einschränkung meiner Nutzung oder Widerspruch gegen meine Nutzung
- eine Kopie davon (Datenübertragbarkeit)

Du hast außerdem das Recht, dich beim britischen Information Commissioner’s Office (ICO) unter [https://ico.org.uk](https://ico.org.uk) zu beschweren.

Um diese Rechte auszuüben, schreib eine E-Mail an **laurensoorschot@icloud.com**. Möglicherweise muss ich prüfen, ob die Anfrage wirklich von dir stammt.

Für Trainingseinheiten und Einstellungen, die nur auf deinem Gerät, in deiner iCloud oder in deinem Concept2 Logbook vorhanden sind, ist der direkteste Weg, sie einzusehen, zu ändern oder zu löschen, die App oder diese Konten. Ich helfe dir gern, die richtige Stelle zu finden, wenn du dich meldest.

---

## Kinder

Row Vault richtet sich nicht an Kinder unter 13 Jahren, und ich erhebe wissentlich keine personenbezogenen Daten von Kindern unter 13 Jahren. Wenn du glaubst, dass ein Kind unter 13 Jahren mir personenbezogene Informationen gesendet hat, schreib bitte eine E-Mail an **laurensoorschot@icloud.com**, und ich werde sie löschen.

---

## Änderungen dieser Richtlinie

Wenn ich diese Richtlinie in einer Weise ändere, die von Bedeutung ist, aktualisiere ich diese Seite und das Datum oben. Bei einer wesentlichen Änderung füge ich außerdem einen kurzen Hinweis in der App oder auf dieser Seite hinzu.

---

## Kontakt

Laurens van Oorschot  
Tunbridge Wells, Vereinigtes Königreich  
**laurensoorschot@icloud.com**

Wenn du eine Frage zu dieser Richtlinie oder zu deinen Informationen hast, schreib mir bitte eine E-Mail.

[Hilfe](support/)

Dies ist eine Übersetzung. Wenn sie von der englischen Version abweicht, gilt die [englische Version](../).
