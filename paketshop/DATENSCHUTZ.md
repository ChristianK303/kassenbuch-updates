# Datenschutzprüfung Paketshop

Stand: Version 1.6.0. Diese Prüfung beschreibt die technische Verarbeitung im Paketshop-Programm. Ob der Betrieb insgesamt die DSGVO erfüllt, hängt zusätzlich von den Regeln und Informationen der Ladenleitung ab.

## Datenfluss

| Vorgang | Daten und Ort |
| --- | --- |
| Paket erfassen | Eingangsdatum, Name, Ablageort, optionale Notiz, Abholfrist, Nummer und interne ID im lokalen WebView2-Profil des Windows-Benutzers. GLS und DPD sowie die beiden Läden sind logisch getrennt. |
| Abholung oder Rücksendung | Der Eintrag wird aus der aktiven Liste gelöscht. Monatliche Nummernzähler und bereits verwendete Nummern bleiben ohne Namen erhalten. |
| Automatische Sicherung | JSON mit allen aktuellen Paketen und Einstellungen im gewählten Sicherungsordner. Die Dateien werden nach einer neuen Sicherung des jeweiligen Dienstes einmal pro Monat bereinigt; die laufende Woche bleibt erhalten. Bei einem inaktiven Dienst kann die letzte Sicherung länger liegen bleiben. |
| Manuelle Sicherung | Eine JSON-Datei am vom Benutzer gewählten Speicherort. Das Programm löscht diese Datei nicht. |
| Programmupdate | Abruf von Versionsdaten und EXE-Dateien über GitHub Pages. Namen und Paketlisten werden dafür nicht übertragen. Der Webserver sieht technisch bedingt die IP-Adresse der Anfrage. |

Die Programmdateien und öffentlichen Update-Pakete enthalten keine echten Paketdaten. Demo-Pakete sind erfundene Beispiele. Die EXE verschlüsselt lokale Daten und Sicherungen nicht selbst.

## Festgestellte Risiken und Maßnahmen

1. **Veralteter Schwabacher PC:** Windows 7 erhält keine regulären Sicherheitsupdates mehr. Der PC sollte auf ein unterstütztes Windows umgestellt werden. Bis dahin nur berechtigte Windows-Konten verwenden, den Zugriff auf Sicherungen begrenzen und unnötige Internetnutzung vermeiden. [Microsoft: Lebenszyklus Windows 7](https://learn.microsoft.com/en-us/lifecycle/products/windows-7).
2. **Kopien nach Abholung:** Eine gelöschte Person kann in älteren JSON-Sicherungen weiterstehen. Die automatische Bereinigung erfasst nur Dateien mit dem Paketshop-Dateimuster im aktuell gewählten Ordner. Frühere Sicherungsordner und selbst exportierte Dateien regelmäßig von Hand prüfen und entfernen. Nach dem Wiederherstellen einer älteren Sicherung bereits erledigte Pakete erneut löschen. Die [BfDI weist beim GLS-Kontext ausdrücklich auf dieses Wiederherstellungsrisiko hin](https://www.bfdi.bund.de/SharedDocs/Downloads/DE/DokumenteBfDI/Kontrollberichte/Post/Kontrollbericht_GLS-GmbH.pdf?__blob=publicationFile&v=4).
3. **Freitext:** Im Feld „Sonstiges“ können unnötige persönliche Angaben stehen. Die Anleitung und die Hilfe fordern deshalb, dort keine Telefonnummern, Adressen, Ausweisnummern oder sensiblen Angaben zu erfassen. Der Shop muss dies im Alltag beachten.
4. **Zugriff auf Dateien:** Bei einem frei gewählten Netzlaufwerk können weitere Personen Zugriff erhalten. Vor der Auswahl eines Sicherungsordners die Windows- und Freigaberechte prüfen. Sicherungsdateien nur geschützt weitergeben.

## Organisatorisch festzulegen

- Wer für die Verarbeitung verantwortlich ist und auf welcher Rechtsgrundlage die Daten für die Paketabholung verarbeitet werden. Die Software legt die Rechtsgrundlage nicht fest.
- Welche Information Empfänger bei oder vor der Erfassung erhalten, einschließlich Zweck, Aufbewahrungsfrist und Kontakt für Betroffenenrechte.
- Wie lange manuelle Exporte, alte Sicherungsordner und eine letzte Sicherung eines inaktiven Dienstes aufbewahrt werden.
- Wer Zugriff hat und wie Löschungen oder Berichtigungen nach einer Wiederherstellung erneut umgesetzt werden.

Maßstab sind insbesondere [Art. 5, 6, 13, 17 und 32 DSGVO](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng/): Datenminimierung, begrenzte Speicherung, Information, Löschung und angemessene Sicherheit. Diese Prüfung ersetzt keine Prüfung der betrieblichen Abläufe durch die verantwortliche Stelle.
