# Packfolio 1.9.5

Eigenständige Packlisten-App für Safari, bereitgestellt über GitHub Pages.

## Installation

`index.html` und die Dokumentationsdateien in das GitHub-Repository kopieren. Vor dem Austausch über **Einstellungen & Daten** eine JSON-Sicherung exportieren. Die Reise- und Lexikondaten liegen lokal im Browser und werden beim Dateiaustausch normalerweise nicht überschrieben.

## Änderungen in 1.7.6

- Deckende, einheitliche Hintergründe für fixierte Kategorieüberschriften.
- Reisezeitraum: Übernachtungen aus Beginn und Ende berechnet, Enddatum-Auswahl nach Beginn angestoßen.
- Gemeinsamer Gegenstandsauswahldialog für globale Suche und einzelne Kategorien.
- Mehrfachauswahl durch wiederholtes Antippen; hinzugefügte Einträge werden markiert.
- Unbekannte Suchbegriffe können als neue Lexikoneinträge angelegt werden.
- Dialogpositionierung bei eingeblendeter iOS-Tastatur über Visual Viewport.
- Kleine Korrekturen gegen horizontales Überlaufen im Reiseformular.

## Hinweise

- Automatisches Öffnen des iOS-Datumsauswahlfensters hängt von Safari ab; das Enddatum ist in jedem Fall direkt auswählbar.
- Bei neuen Gegenständen aus der globalen Suche wird die Kategorie zunächst über einen einfachen Eingabedialog abgefragt.
- Inhaltliche Dubletten im Lexikon werden bewusst nicht automatisch zusammengeführt.
- Änderungen an der Reise- und Packlistenlogik bitte auf einem Testeintrag prüfen.


## Version 1.7.6
- Ein einziges Schließen-Symbol im Gegenstand-Auswahldialog.
- Neue Gegenstände erhalten eine grafische Kategorieauswahl mit Farben und Illustrationen statt eines iOS-Texteingabefensters.
- Zurück zur Suche ohne Verlust des Suchbegriffs.

## Version 1.8.3
- Im Lexikon kann ein Gegenstand nach Sicherheitsabfrage endgültig gelöscht werden.
- Bestehende Packlisten bleiben mit Mengen und Packstatus erhalten.
- Gelöschte Standardgegenstände bleiben auch nach einem Neustart aus dem Lexikon ausgeblendet.
- JSON-Backups enthalten die Löschmarkierungen.

## Verwaltung ab 1.8.3

Unter Einstellungen & Daten können Vorlagen und Kategorien bearbeitet werden. Vorlagenänderungen betreffen nur neue Reisen. Kategorieänderungen ordnen Gegenstände in vorhandenen Reisen und im Lexikon neu zu. Vor Änderungen empfiehlt sich ein JSON-Export.


Version 1.8.3: Einheitliche Packfolio-Dialoge statt Browser-Prompts und -Bestätigungen, Toast-Meldungen, verbesserte Vorlagen-Duplizierung und Scrollpositions-Erhalt.

## Version 1.8.4

Der Vorlageneditor öffnet sich über „Bearbeiten“. Neue Vorlagen erscheinen nach „Vorlage speichern“ in der Liste. „Abbrechen“ verwirft den Entwurf.

## Oberfläche in 1.9.0

„Weiterpacken“ öffnet die aktuelle Reise. In der Packliste zeigt „Nur offene“ die ausstehenden Gegenstände. Die Reisevorschau zählt auch die ausgewählten Gegenstände aus „Aus Vergessenem lernen“.

Reisezeilen öffnen die Packliste. Über das Menü (…) kannst du eine Reise wiederverwenden, archivieren oder löschen.

Unter „Passende Ergänzungen“ kennzeichnet ✓ die Vorschläge, die schon auf der Packliste stehen.

## Immer einpacken
Im Lexikon beim Gegenstand Standardmenge und „Immer einpacken“ speichern. Beim Reiseanlegen lassen sich Standards für diese Reise ganz abwählen. Die aufklappbare Vorschau zeigt Namen und Mengen. Bei Überschneidungen gilt die höchste Menge. Direktes Wiederverwenden im Reisemenü erstellt weiterhin eine Kopie.

PDF-Spalten werden anhand der tatsächlichen Zeilenhöhen ausgeglichen. Die Eigenschaft für festliche Reisen heißt „Festlicher Anlass / Hochzeit“.

„Immer einpacken“ ist direkt bei der Standardmenge im Lexikon sichtbar.

## Verwaltung
In den Einstellungen führen Menüzeilen zu Lexikon, Vorlagen, Kategorien und zur Datensicherung. Tippe auf einen Vorlagen- oder Kategorienamen zum Bearbeiten. Über „Sortieren“ lässt sich die Kategorienreihenfolge ändern. Weitere Aktionen liegen im Menü (…). Reisen lassen sich über ihr jeweiliges Menü umbenennen.
