# Datenschutzprüfung Paketshop

Stand: Version 1.7.2. Diese Prüfung beschreibt die technische Verarbeitung im Paketshop-Programm. Ob der Betrieb insgesamt die DSGVO erfüllt, hängt zusätzlich von den Regeln und Informationen der Ladenleitung ab.

## Datenfluss

| Vorgang | Daten und Ort |
| --- | --- |
| Paket erfassen | Eingangsdatum, Name, Ablageort, optionale Notiz, Abholfrist, Nummer und interne ID werden mit AES-256-GCM im lokalen WebView2- oder Browserprofil verschlüsselt. GLS und DPD sowie die beiden Läden sind logisch getrennt. |
| Abholung oder Rücksendung | Der Eintrag wird aus der aktiven Liste gelöscht. Monatliche Nummernzähler und bereits verwendete Nummern bleiben ohne Namen erhalten. |
| Automatische Sicherung | Die Windows-EXE schreibt eine verschlüsselte JSON-Datei mit den aktuellen Paketen und Einstellungen in den gewählten Sicherungsordner. Sie sichert täglich und nach Änderungen. Nach einer erfolgreichen neuen Sicherung bleibt nur die neueste Datei je Paketdienst erhalten. Die separat geöffnete HTML-Datei benötigt einen täglichen manuellen Export. |
| Manuelle Sicherung | Eine verschlüsselte JSON-Datei am vom Benutzer gewählten Speicherort. Das Programm löscht diese Datei nicht. |
| Liste drucken | Die aktuell angezeigten Paketdaten werden an den gewählten Drucker oder in eine Druckdatei übergeben. Papierausdrucke und gespeicherte Druckdateien sind nicht durch das Ladenpasswort verschlüsselt. |
| Programmupdate | Abruf von Versionsdaten und EXE-Dateien über die Website technik-kastl.de (ausgeliefert über Cloudflare), bis Version 1.7.2 und als Rückfall über GitHub Pages. Namen und Paketlisten werden dafür nicht übertragen. Der Webserver sieht technisch bedingt die IP-Adresse der Anfrage. |

Die Programmdateien und öffentlichen Update-Pakete enthalten keine echten Paketdaten. Demo-Pakete sind erfundene Beispiele. Der Schlüssel wird aus einem Ladenpasswort mit PBKDF2-HMAC-SHA-256 (600.000 Durchläufe und zufälligem Salz) abgeleitet. Das Passwort wird nicht gespeichert. Die verschlüsselten Daten lassen sich ohne dieses Passwort nicht wiederherstellen. [Web Crypto API](https://developer.mozilla.org/en-US/docs/Web/API/SubtleCrypto/deriveKey), [OWASP zur Passwortableitung](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html).

## Festgestellte Risiken und Maßnahmen

1. **Veralteter Schwabacher PC:** Windows 7 erhält keine regulären Sicherheitsupdates mehr. Der PC sollte auf ein unterstütztes Windows umgestellt werden. Bis dahin nur berechtigte Windows-Konten verwenden, den Zugriff auf Sicherungen begrenzen und unnötige Internetnutzung vermeiden. [Microsoft: Lebenszyklus Windows 7](https://learn.microsoft.com/en-us/lifecycle/products/windows-7).
2. **Kopien nach Abholung:** Eine gelöschte Person kann bis zur nächsten erfolgreichen Sicherung in der letzten verschlüsselten JSON-Datei stehen. Die automatische Bereinigung erfasst nur Dateien mit dem Paketshop-Dateimuster im aktuell gewählten Ordner. Frühere Sicherungsordner und selbst exportierte Dateien regelmäßig von Hand prüfen und entfernen. Nach dem Wiederherstellen einer älteren Sicherung bereits erledigte Pakete erneut löschen. Die [BfDI weist beim GLS-Kontext ausdrücklich auf dieses Wiederherstellungsrisiko hin](https://www.bfdi.bund.de/SharedDocs/Downloads/DE/DokumenteBfDI/Kontrollberichte/Post/Kontrollbericht_GLS-GmbH.pdf?__blob=publicationFile&v=4).
3. **Freitext:** Im Feld „Sonstiges“ können unnötige persönliche Angaben stehen. Die Anleitung und die Hilfe fordern deshalb, dort keine Telefonnummern, Adressen, Ausweisnummern oder sensiblen Angaben zu erfassen. Der Shop muss dies im Alltag beachten.
4. **Zugriff auf Dateien:** Bei einem frei gewählten Netzlaufwerk können weitere Personen Zugriff erhalten. Vor der Auswahl eines Sicherungsordners die Windows- und Freigaberechte prüfen. Sicherungsdateien nur geschützt weitergeben.
5. **Altbestände:** Vor Version 1.7.0 lagen Paketlisten und JSON-Sicherungen unverschlüsselt vor. Beim ersten Entsperren werden aktive Listen verschlüsselt und neue automatische Sicherungen ersetzen die alten Dateien im aktuellen Ordner. Manuelle Exporte und Dateien in früheren Ordnern bleiben unverändert und müssen nach Prüfung von Hand gelöscht werden. Reste in Browser- oder Dateisystemspeicher können technisch bestehen bleiben; die Umstellung ersetzt keine Laufwerksverschlüsselung.
6. **Passwortverlust:** Es gibt keinen Wiederherstellungsschlüssel beim Anbieter. Das Passwort sicher außerhalb des PCs verwahren und die Wiederherstellung einer verschlüsselten Sicherung testen.
7. **Ausdrucke:** Gedruckte Listen enthalten Namen und Paketangaben. Papier und gespeicherte PDF-Dateien vor unbefugtem Zugriff schützen und nach Gebrauch vernichten oder löschen.

## Organisatorisch festzulegen

- Wer für die Verarbeitung verantwortlich ist und auf welcher Rechtsgrundlage die Daten für die Paketabholung verarbeitet werden. Die Software legt die Rechtsgrundlage nicht fest.
- Welche Information Empfänger bei oder vor der Erfassung erhalten, einschließlich Zweck, Aufbewahrungsfrist und Kontakt für Betroffenenrechte.
- Wie lange manuelle Exporte, alte Sicherungsordner und die letzte Sicherung eines inaktiven Dienstes aufbewahrt werden.
- Wer Zugriff hat und wie Löschungen oder Berichtigungen nach einer Wiederherstellung erneut umgesetzt werden.

Maßstab sind insbesondere [Art. 5, 6, 13, 17 und 32 DSGVO](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng/): Datenminimierung, begrenzte Speicherung, Information, Löschung und angemessene Sicherheit. Diese Prüfung ersetzt keine Prüfung der betrieblichen Abläufe durch die verantwortliche Stelle.
