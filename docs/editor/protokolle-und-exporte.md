# Protokolle und Exporte einrichten

Mit **Protokollen und Exporten** geben Einsatzkräfte Daten aus einem Einsatz weiter: als kurze Lagemeldung per Messenger oder als formatiertes Protokoll, das bei dir im HEiDi-Editor ankommt. Diese Seite zeigt, wie du einen Export im Paket anlegst, in der App sichtbar machst und die gesendeten Berichte ansiehst.

Ein Export entsteht in vier Schritten:

1. **Export anlegen** und festlegen, ob er geteilt oder an den Server gesendet wird
2. **Felder auswählen**, die der Export enthält
3. **Export in der App einblenden** mit einer WENN-DANN-Regel
4. **Paket veröffentlichen**

Danach kann dein Team den Export im Einsatz verschicken, und du siehst die gesendeten Berichte unter **Protokolle & Exporte**.

## Exporte im Paket anlegen

Du findest die Exporte eines Pakets im Modul **Protokolle & Exporte**. Die Liste **Protokolle & Exporte erstellen** zeigt alle Exporte des Pakets mit **Bezeichnung**, **Typ** und **Beschreibung**.

![Liste der Protokolle und Exporte eines Pakets im HEiDi-Editor](../assets/screenshots/editor-protokolle-liste.jpg){ .screenshot-desktop }

- Mit **Neu** unten rechts legst du einen Export an.
- Der **Stift** unter **Einstellungen** öffnet die Eigenschaften eines Exports.
- Das **Auge** unter **Export bearbeiten** öffnet die Liste seiner Felder.

!!! tip "Breite Tabelle"
    Auf kleineren Bildschirmen ist die Spalte **Einstellungen** nach rechts verschoben. Scrolle die Tabelle dann zur Seite.

### Eigenschaften eines Exports

![Eigenschaften eines Exports: Bezeichnung, Bezugs-Typ, Beschreibung und die beiden Versandarten](../assets/screenshots/editor-protokoll-eigenschaften.jpg){ .screenshot-desktop }

| Feld | Bedeutung |
|---|---|
| **Bezeichnung** | So heißt der Export in der App, z. B. „Kurzlagemeldung Spontanhilfe“. |
| **Bezugs-Typ** | Aus welchem Teil der Einsatzdokumentation der Export seine Daten holt: **Einsatz**, **Fall**, **Person** oder **Checkliste**. Bei **Person** wählst du zusätzlich die **Personengruppe**, z. B. „Betreute Person“. |
| **Nur Container für andere Protokolle** | Der Export kann nicht allein verschickt werden. Er dient als Baustein, den du in einen anderen Export einbettest. |
| **Beschreibung** | Wofür der Export gedacht ist. Sie hilft dir und deinem Team in der Liste. |
| **Hochladen zum Server** | In der App erscheint **An Server senden**. Der Bericht landet bei dir im Editor, formatiert zum Ausdrucken und maschinenlesbar zum Weiterverarbeiten. |
| **Lokales Teilen** | In der App erscheint **Teilen**. Die Daten werden als unformatierter Text verschickt, z. B. über WhatsApp, Signal oder E-Mail. Der Text geht nicht über den HEiDi-Server. |

Du kannst beide Versandarten gleichzeitig einschalten. Ist keine eingeschaltet, kann der Export in der App nicht verschickt werden.

Änderungen übernimmst du mit **Speichern**.

## Felder des Exports festlegen

Ein neuer Export ist leer. Welche Daten er enthält, legst du im **Protokoll Live-Editor** fest. Du öffnest ihn mit dem **Auge** unter **Export bearbeiten**.

![Protokoll Live-Editor mit drei Feldern und der Live-Vorschau](../assets/screenshots/editor-protokoll-live-editor.jpg){ .screenshot-desktop }

Links stehen die Felder des Exports, rechts zeigt die **Live-Vorschau (Draft)**, wie der formatierte Bericht aussieht. Mit **Vorschau aktualisieren** lädst du die Vorschau neu.

1. Klicke auf **Element hinzufügen**.
2. Wähle den **Element-Typ**:
    - **CONTENT**: ein Formularfeld aus dem Einsatz, z. B. Alarmzeit oder Einsatzstichwörter
    - **STATIC_TEXT**: ein fester Text, z. B. eine Überschrift oder ein Hinweis
    - **CONTAINER**: bettet einen anderen Export ein, der als **Nur Container** angelegt ist
3. Wähle bei **CONTENT** unter **Formularfeld** das Feld aus. Zur Auswahl stehen die Felder aus dem [Fall-Management](pakete.md#fall-management) und die eingebauten Felder wie **Alarmzeit** und **Einsatzstichwörter**.
4. Wähle das **Layout**, z. B. **TEXT_SINGLE_LINE** für Feldname und Wert in einer Zeile. Für Auswahlfelder mit mehreren Werten gibt es die **LIST_…**-Layouts.
5. Bei Bedarf passt du Schriftgröße, Farbe, Ausrichtung und Rahmen für **Feld-Titel** und **Feld-Wert** an.
6. Klicke auf **Speichern & Aktualisieren**.

![Formular für ein neues Element im Protokoll Live-Editor](../assets/screenshots/editor-protokoll-element.jpg){ .screenshot-desktop }

Die **Position** bestimmt die Reihenfolge. Elemente mit **gleicher Positionsnummer** erscheinen nebeneinander in einer Zeile. Mit den Pfeilen unter **Aktionen** verschiebst du ein Element, mit dem Stift bearbeitest du es, mit dem Papierkorb löschst du es.

!!! info "Gut zu wissen"
    Die Gestaltung mit Schrift, Farben und Rahmen gilt für den formatierten Bericht, den du im Editor ansiehst und druckst. Beim **Teilen** verschickt die App nur Text: eine Zeile pro Feld, im Format „Feldname: Wert“.

## Export in der App einblenden

Ein Export erscheint in der [Einsatzübersicht](../app/einsaetze.md) erst, wenn eine [WENN-DANN-Regel](regeln.md) ihn einblendet.

1. Öffne im Paket **WENN-DANN-Regeln** und dort die passende Regel, oder lege mit **Neu** eine an.
2. Klicke auf **Neue DANN-Aktion**.
3. Wähle als **Aktionstyp** **Export versenden**.
4. Wähle unter **Export** den Export aus und gib bei Bedarf einen **Anzeigetext** ein.
5. Klicke auf **Speichern**.

![Neue DANN-Aktion mit dem Aktionstyp Export versenden](../assets/screenshots/editor-dann-export-versenden.jpg){ .screenshot-desktop }

Eine Regel ohne WENN-Bedingung zeigt den Export bei **jedem** Einsatz. Mit einer Bedingung, z. B. einem bestimmten Einsatzstichwort, erscheint er nur bei passenden Einsätzen.

## Veröffentlichen und testen

Neue Exporte und Felder kommen erst in der App an, wenn du das Paket in der Paketliste **veröffentlichst**, siehe [Veröffentlichen](pakete.md#veroffentlichen).

!!! tip "Vorher testen"
    Öffne den **HEiDi-Simulator**, aktualisiere dort das Paket, lege einen Testeinsatz an und verschicke den Export einmal. So siehst du, ob alle Felder gefüllt sind, bevor dein Team den Export nutzt.

## So sieht der Export in der App aus

In der Einsatzübersicht steht der Export mit dem Zusatz **Datenexport**. Das Ausrufezeichen rechts zeigt, dass er noch nicht gesendet wurde.

<div class="screenshots" markdown>
<figure markdown>
![Export „Kurzlagemeldung Spontanhilfe“ in der Einsatzübersicht](../assets/screenshots/export-im-einsatz.jpg){ .screenshot }
<figcaption>Export in der Einsatzübersicht</figcaption>
</figure>
<figure markdown>
![Vorschau eines Exports mit dem Button Teilen](../assets/screenshots/export-vorschau.jpg){ .screenshot }
<figcaption>Vorschau mit **Teilen**</figcaption>
</figure>
<figure markdown>
![Vorschau eines Exports mit dem Button An Server senden](../assets/screenshots/export-an-server-senden.jpg){ .screenshot }
<figcaption>Vorschau mit **An Server senden**</figcaption>
</figure>
</div>

Wie deine Einsatzkräfte einen Export verschicken, steht unter [Protokoll absenden](../app/checklisten-und-protokolle.md#protokoll-absenden).

## Gesendete Berichte ansehen

Alle Berichte, die dein Team mit **An Server senden** übermittelt hat, findest du in der Seitenleiste unter **Protokolle & Exporte**. Die Übersicht zeigt je Paket die **Anzahl** der Berichte und das Datum des neuesten.

![Übersicht Protokolle & Exporte mit der Anzahl gesendeter Berichte je Paket](../assets/screenshots/editor-protokolle-uebersicht.jpg){ .screenshot-desktop }

Mit **Anzeigen** öffnest du die Berichte eines Pakets. Zu jedem Bericht siehst du **Bezeichnung**, **Buildnummer** der Paketversion, **Uploader** und **Upload-Datum**.

![Liste der gesendeten Berichte eines Pakets](../assets/screenshots/editor-protokolle-paket.jpg){ .screenshot-desktop }

| Button | Was passiert |
|---|---|
| **Drucken** | druckt den formatierten Bericht; über den Druckdialog deines Browsers kannst du ihn auch als PDF speichern |
| **JSON-Download** | lädt den Bericht als JSON-Datei herunter, z. B. zur Auswertung in einem anderen Programm |
| **Ansehen** | zeigt den Bericht in drei Ansichten: **Formatiert (HTML/PDF)**, **Maschinenlesbar (JSON)** und **Unformatierter Text (TXT)** |
| **Löschen** | entfernt den Bericht vom Server |

![Ein gesendeter Bericht in der Ansicht Formatiert (HTML/PDF)](../assets/screenshots/editor-protokoll-ansehen.jpg){ .screenshot-desktop }

Berichte, die per **Teilen** verschickt wurden, erscheinen hier nicht. Sie gehen direkt vom Gerät an die Empfänger.

!!! warning "Wer sieht die Berichte?"
    Gesendete Berichte können Daten über betreute Personen enthalten. Wer sie einsehen darf, legst du über die Rollen der [Mitarbeiter](pakete.md#mitarbeiter) fest, z. B. mit der Rolle **Exporte-Einseher**. Nimm nur die Felder in einen Export auf, die der Empfänger wirklich braucht.
