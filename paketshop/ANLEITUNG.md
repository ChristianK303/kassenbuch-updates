# Paketshop

**Pro Laden einen festen PC verwenden.** Die HTML-Dateien speichern im Browserprofil, die Windows-Programme in ihrem eigenen WebView2-Profil. Beide Speicher sind lokal auf dem jeweiligen PC. Andere PCs sehen die Einträge nicht automatisch.

Im Programm öffnet **? Anleitung** oben rechts eine kurze Bedienungsanleitung. Sie ist auch ohne Internet in der EXE verfügbar.

## Windows-Programme

Fertige Programme im Ordner [Programme](Programme/): **Paketshop-Schwabach.exe** und **Paketshop-Nuernberg.exe**. Seit Version 1.6.0 sind sie wie das Kassenbuch mit .NET Framework 4.8 und WebView2 gebaut. Jede Laden-EXE läuft auf 32- und 64-Bit-Windows. Die Dateien mit `-32bit` enthalten dieselbe EXE und bleiben für bestehende Installationen mit diesem Dateinamen verfügbar. Logos und Oberfläche sind eingebaut. Schwabach nutzt Windows 7: Dort sind Windows 7 SP1, [.NET Framework 4.8](https://learn.microsoft.com/dotnet/framework/get-started/system-requirements) und [WebView2 Runtime 109](https://blogs.windows.com/msedgedev/2022/12/09/microsoft-edge-and-webview2-ending-support-for-windows-7-and-windows-8-8-1/) nötig. Das eingebettete [WebView2-SDK 1.0.1518.46](https://learn.microsoft.com/microsoft-edge/webview2/release-notes/sdk/1-0-1518-46) ist darauf abgestimmt. Ein Laufzeittest auf Windows 7 steht noch aus.

**Erster Start mit automatischer Einrichtung:** Für Schwabach `Paketshop-Start-Schwabach.exe` zusammen mit `Paketshop-Schwabach.exe` in denselben Ordner kopieren. Für Nürnberg entsprechend `Paketshop-Start-Nuernberg.exe` und `Paketshop-Nuernberg.exe`. Danach **Paketshop-Start** per Doppelklick öffnen. Der Starter prüft .NET Framework 4.8 und WebView2, lädt fehlende Komponenten direkt von Microsoft und installiert sie. Dafür braucht der PC Internet. Die Windows-Nachfrage nach Administratorrechten bestätigen. Ist nach der .NET-Installation ein Neustart nötig, den PC neu starten und denselben Starter nochmals öffnen. Danach öffnet sich der Paketshop. Bei späteren Starts kann derselbe Starter verwendet werden; bereits vorhandene Komponenten werden nicht erneut installiert. Ohne Windows 7 Service Pack 1 zeigt der Starter einen Hinweis; zunächst SP1 über Windows Update installieren. Fehlermeldungen nennen den nächsten Schritt.

Die Start-Datei bleibt neben der Programm-EXE. Automatische Programmupdates ersetzen weiterhin nur die Programm-EXE. Die persönlichen Paketdaten und Sicherungen bleiben im Windows-Benutzerprofil. Vor dem Umstieg auf die verschlüsselte Version 1.7.0 für jeden Dienst **Sichern** wählen und die bisherige Datei geschützt aufbewahren, bis Bestand und neue verschlüsselte Sicherung geprüft sind.

**Passwort pro Laden:** Beim ersten Start von Version 1.7.0 ein Passwort mit mindestens 12 Zeichen festlegen und zur Kontrolle zweimal eingeben. Danach erscheint beim Start nur ein Passwortfeld; das Passwort wird einmal eingegeben. In Schwabach gilt dasselbe Passwort für GLS und DPD; Nürnberg hat ein eigenes Passwort. Das Passwort sicher außerhalb des PCs aufbewahren. Es wird nicht gespeichert und kann nicht zurückgesetzt werden. Ohne Passwort lassen sich die verschlüsselten Paketdaten und Sicherungen nicht mehr öffnen. HTML-Datei und EXE verwenden getrennte Browserprofile; bei der Einrichtung dasselbe Ladenpasswort wählen.

**Umstieg von HTML auf EXE:** In der bisherigen HTML-Datei für jeden verwendeten Dienst unten **Sichern** wählen. Die passende EXE öffnen, denselben Dienst wählen und über **Einlesen** die Sicherung übernehmen. In Schwabach GLS und DPD getrennt übertragen. Anzahl, Einstellungen und nächste Nummer prüfen. Danach nur im EXE-Programm weiterarbeiten. Eine neue EXE-Version für denselben Standort nutzt den gespeicherten Bestand weiter.

Beim Austausch einer EXE vorher im Programm für jeden Dienst eine Sicherung anlegen. Die gespeicherten Pakete liegen im lokalen WebView2-Profil des Windows-Benutzers und sind nicht Bestandteil der EXE. Browserdaten oder das Windows-Profil nicht ohne Sicherung löschen.

**Test der Version 1.7.0:** Vor dem Start in der bisherigen EXE für jeden verwendeten Paketdienst **Sichern** wählen. Die bisherige EXE schließen und die passende Programm-EXE und die Start-EXE aus `Programme/` in einen eigenen Testordner kopieren. Die Start-EXE öffnen, das Ladenpasswort festlegen und bei jedem Dienst Paketzahl, Monatsnummern, Ablageorte und Fristansichten prüfen. Das Programm schließen und mit Passwort erneut öffnen. Unter **Einstellungen** den Sicherungsordner prüfen; die neueste automatische Sicherung einlesen und Bestand erneut vergleichen. Beide Fassungen nicht gleichzeitig öffnen, weil sie dasselbe lokale WebView2-Profil verwenden. Erst nach diesem Test die bisherige EXE ersetzen.

## Automatische Programmupdates

Ab Version **1.2.0** prüft die Windows-App beim Start und später erneut die Paketshop-Update-Seite. Ab Version **1.7.3** liegt sie auf technik-kastl.de; antwortet die Website nicht, fragt das Programm ersatzweise die frühere Seite bei GitHub. Eine neuere Version für denselben Laden und dieselbe Windows-Architektur wird per SHA-256 geprüft. Nach fünf Minuten ohne Bedienung sichert das Programm den aktuellen Bestand, schließt das Fenster, ersetzt die EXE und startet neu. Ab Version **1.5.0** liegt die bisherige EXE als `Paketshop-Schwabach-Vorversion.exe` beziehungsweise `Paketshop-Nuernberg-Vorversion.exe` im gewählten Sicherungsordner. Beim nächsten Update wird diese eine Vorversion ersetzt. Neue `.alt-...`-Dateien im Programmordner werden nicht mehr angelegt; vorhandene Dateien dieses Musters entfernt das nächste erfolgreiche Update. Die Paketdaten und automatischen Sicherungen bleiben beim Dateiaustausch erhalten.

Unter **Einstellungen** lassen sich automatische Programmupdates abschalten oder über **Jetzt auf Updates prüfen** manuell prüfen. Bei einer verfügbaren Version erscheint **Jetzt aktualisieren** unten im Fenster. Wenn der Programmordner nicht beschreibbar ist oder das Netzwerk ausfällt, bleibt die bisherige EXE erhalten. Dann die neue EXE von der Update-Seite herunterladen (den Link gibt es bei Technik-Kastl) und im Programmordner ersetzen.

**Einmaliger Umstieg:** Version 1.1 hat noch keinen Updater. Version 1.2.0 einmal manuell herunterladen und die bisherige EXE am selben Ort ersetzen. Danach funktionieren künftige Updates automatisch. Für diesen Schritt vorher für jeden Paketdienst **Sichern** wählen.

## Mit Testpaketen üben

[Demo Schwabach](Demo_Schwabach.html) oder [Demo Nürnberg](Demo_Nuernberg.html) öffnen. Pro Paketdienst gibt es acht Pakete im Lager und zwei zum Zurückschicken. Die festen Ablageorte des jeweiligen Ladens sind eingerichtet. In Schwabach unter GLS nach „Lina Müller“ suchen, um zwei Pakete für denselben Namen zu finden.

Die Demo speichert Änderungen nur im geöffneten Tab. **Demo zurücksetzen** oder Neuladen stellt alle Beispiele wieder her. Echte Pakete und Einstellungen bleiben unberührt.

## Einrichten

- [Paketshop Schwabach](Paketshop_Schwabach.html) per Doppelklick öffnen. Oben GLS oder DPD wählen. Beim Start ist GLS aktiv.
- [Paketshop Nürnberg](Paketshop_Nuernberg.html) per Doppelklick öffnen. Hier gibt es ausschließlich GLS.

Beide Dateien funktionieren einzeln. Der frühere Einstieg Paketshop.html enthält nur noch Verknüpfungen. Beim Umstieg im selben Browserprofil zuerst den Bestand und die nächste Nummer prüfen. Falls Daten fehlen, vor der ersten Erfassung die letzte Sicherung einlesen.

Unter **Einstellungen** die Lagerfrist und die Zählweise prüfen. Die Ablageorte sind bereits hinterlegt. In Nürnberg sind es RK, RKA, RKR, V und Vr. In Schwabach sind es Gondel, Regal, Gondel boden und Regal boden. Sie lassen sich bei Bedarf mit jeweils einem Ort pro Zeile ändern. In Schwabach gelten Änderungen für GLS und DPD getrennt.

Beim ersten Öffnen einer bestehenden Installation werden die hier genannten Ablageorte übernommen. Die bisherigen Orte bleiben an bereits erfassten Paketen sichtbar. Die neue Frist gilt für neue Pakete und bei Änderung des Eingangsdatums. Bestehende Abholtermine und bisherige Ablageorte bleiben sonst erhalten.

## Sortieren

Über der Liste **Sortieren** wählen. Möglich sind Eingangsdatum, Abholfrist, Name, Ablageort und Nummer in den angezeigten Richtungen. Die Auswahl gilt für „Im Lager“, „Frist endet bald“ und „Zurückschicken“. „Standard“ zeigt im Lager die neuesten Eingänge und bei den beiden Fristansichten die früheste Frist zuerst.

Die Logos stammen aus den offiziellen [GLS-Mediendateien](https://gls-group.com/RO/en/press-room/) und von der [DPD-Presse-Seite](https://www.dpd.com/de/de/unternehmen/presse/). Sie liegen im Ordner `logos/` und müssen beim Kopieren der HTML-Dateien mitgenommen werden.

## Liste drucken

Den Paketdienst wählen, bei Bedarf die Sortierung einstellen und **Liste drucken** drücken. Ein Ausdruck enthält die drei Bereiche **Im Lager**, **Frist endet bald** und **Zurückschicken** gemeinsam. Die Suche und die gerade gewählte Bildschirmansicht schränken den Ausdruck nicht ein. „Frist endet bald“ ist eine Teilmenge von „Im Lager“; diese Pakete stehen deshalb in beiden Bereichen. Oben stehen Laden, Paketdienst, Druckdatum und Sortierung; jeder Bereich zeigt seine Anzahl. Bedienknöpfe werden nicht mitgedruckt. Das funktioniert in der EXE und in den einzeln geöffneten HTML-Dateien.

Der Ausdruck ist für A4-Hochformat mit größerer Schrift eingerichtet. Bei vielen Paketen läuft die Liste automatisch auf der nächsten Seite weiter.

Ausdrucke mit Namen geschützt aufbewahren. Nicht mehr benötigte Listen vernichten, insbesondere wenn Pakete zwischenzeitlich abgeholt wurden.

## Pakete verwalten

1. **Paket erfassen** wählen. Datum prüfen, Name eingeben und Ablageort aus der Liste wählen. Sonstiges ist freiwillig. Die Frist mit dem Scanner vergleichen und bei Bedarf anpassen. Speichern.
2. Die bestätigte Nummer mit Monat und Paketdienst aufs Paket schreiben. Jede der drei Listen beginnt je Eingangsmonat bei 001. Bei nachträglicher Änderung des Monats wird eine neue Nummer vergeben. Alte Nummern werden auch nach Abholung nicht erneut vergeben.
   **Alte Liste manuell übernehmen:** Für jedes noch vorhandene Paket **Paket erfassen** öffnen, Eingangsdatum, Name, Ablageort und Abholfrist der alten Liste eintragen. **Nummer aus alter Liste übernehmen** einschalten und die bisherige Zahl eingeben. Schwabach GLS und DPD getrennt übernehmen. Pro Eingangsmonat und Paketdienst darf eine Nummer im aktuellen Bestand nur einmal vorkommen. Eine doppelte Nummer wird mit einer verständlichen Meldung abgelehnt. Die automatische Nummerierung läuft danach oberhalb der höchsten übernommenen Nummer weiter. Falls die alte Liste dieselbe Nummer doppelt verwendet, die Packstücke vor der Übernahme eindeutig neu beschriften.
3. Zum Abholen unter **Im Lager** nach Name, Nummer oder Ablageort suchen. Bei gleicher Nummer das Eingangsdatum prüfen. Nach Übergabe **Abgeholt** wählen und das Löschen bestätigen. Sobald das letzte Paket eines Empfängers abgeholt wurde, leert sich die Suche automatisch.
4. Täglich **Zurückschicken** für jeden Dienst prüfen. Die Liste zeigt ab dem Tag nach Fristende die fälligen Pakete, älteste Frist zuerst. Bei abweichender Frist über **Ändern** den letzten Abholtag korrigieren. Nach Übergabe an den Fahrer **Zurückgeschickt** bestätigen. Das löscht den Eintrag. Der Versand selbst erfolgt über den Paketdienst.

## Voreingestellte Fristen

Das PC-Datum muss stimmen. Die Listen aktualisieren sich beim Öffnen und während der Nutzung alle 30 Sekunden. Die Suche gilt nur für die angezeigte Liste.

- [GLS](https://www.gls-pakete.de/paketshops) zählt acht Arbeitstage ab dem Folgetag. Das Programm zählt Montag bis Freitag. Feiertage werden nicht gesondert erkannt.
- [DPD](https://www.dpd.com/de/de/faq/wie-lange-habe-ich-zeit-mein-paket-im-paketshop-oder-an-einer-paketstation-abzuholen/) zählt sieben Kalendertage ab dem Folgetag. Bei Eingang am Montag ist der nächste Montag noch eingeschlossen.

## Automatische Sicherungen der Windows-Programme

Die EXE legt beim Öffnen und mindestens einmal täglich sowie nach jeder gespeicherten Änderung automatisch eine **verschlüsselte** JSON-Sicherung an. Das gilt getrennt für GLS und DPD. Im unteren Bereich steht **Automatisch gesichert**, sobald die Datei geschrieben wurde. Bei einem Fehler erscheint ein Hinweis mit dem nächsten Schritt.

Die einzeln im Browser geöffnete HTML-Datei darf aus Sicherheitsgründen keinen Sicherungsordner automatisch beschreiben. Dort **täglich selbst „Sichern“ wählen** und die verschlüsselte Datei geschützt ablegen.

Nach jeder erfolgreichen neuen Sicherung entfernt das Programm die älteren automatischen Sicherungen desselben Paketdienstes im gewählten Ordner. **Nur die neueste Datei pro Dienst bleibt erhalten.** In Schwabach können daher eine GLS- und eine DPD-Datei liegen. Selbst exportierte Dateien über **Sichern** und die EXE-Vorversion sind davon nicht betroffen. Nach einem Wechsel des Sicherungsordners bleiben Dateien am alten Ort erhalten und müssen dort von Hand entfernt werden.

Die Dateien liegen anfangs unter `%APPDATA%\Druckertankwart-Paketshop-Schwabach\Sicherungen` beziehungsweise `%APPDATA%\Druckertankwart-Paketshop-Nürnberg\Sicherungen`. Unter **Einstellungen → Sicherungsordner → Ordner wählen** kann ein anderer Ordner gewählt werden. Die Auswahl gilt für den ganzen Laden, also in Schwabach für GLS und DPD. Das Programm prüft, ob der Ordner beschreibbar ist, und kopiert vorhandene automatische Sicherungen dorthin. Die bisherigen Dateien bleiben erhalten. Die Einstellung liegt im Windows-Benutzerprofil. Bei einem nicht erreichbaren Laufwerk den Ordner erneut wählen oder das Laufwerk verbinden. Die .NET-Fassung verwendet denselben WebView2-Profilpfad und dieselbe lokale Adresse wie die bisherige Go-EXE, damit der vorhandene Paketbestand erhalten bleibt. Vor dem ersten Wechsel trotzdem für jeden Dienst **Sichern** wählen.

Über **Automatische Sicherungen** kann eine vorhandene Kopie direkt im Programm ausgewählt und eingelesen werden. Das Programm sichert einen vorhandenen Bestand vorher nochmals automatisch. Anschließend Paketzahl und Nummern prüfen. Für einen PC-Wechsel weiterhin **Sichern** verwenden und die Datei auf den neuen PC kopieren.

## Sichern und umziehen

Regelmäßig und vor einem Wechsel von PC, Browser, HTML auf EXE oder Dateipfad unten **Sichern** wählen. In Schwabach einzeln für GLS und DPD wiederholen. Neue JSON-Dateien enthalten Paketdaten, Einstellungen und Monatszähler nur verschlüsselt. Geschützt ablegen und veraltete Kopien entfernen. Eine Abholung löscht die letzte Sicherung nicht sofort; sie wird nach der nächsten erfolgreichen Sicherung ersetzt.

Am Ziel dieselbe Filiale und denselben Dienst wählen. In einer leeren Liste über **Einlesen** die neueste passende Sicherung wählen und bei Nachfrage deren Passwort eingeben. Beide Anzahlen und die nächste Nummer prüfen. Danach nur am neuen PC weiterarbeiten. Eine ältere unverschlüsselte Sicherung kann noch eingelesen werden; nach erfolgreicher Übernahme diese alte Datei von Hand löschen.

## Datenschutz im Laden

Das Programm speichert Eingangsdatum, Name, Ablageort, optionale Notiz, Abholfrist und Nummer verschlüsselt im Windows-Benutzerprofil beziehungsweise im Browserprofil der HTML-Version. Neue automatische und selbst exportierte JSON-Sicherungen sind ebenfalls verschlüsselt. Die Update-Prüfung lädt nur Versionsdaten und EXE-Dateien; Paketdaten werden dabei nicht hochgeladen. Die Stores Schwabach und Nürnberg sind getrennt.

- Nur Angaben erfassen, die für Lagerung und Ausgabe nötig sind. Im Feld **Sonstiges** keine Telefonnummern, Adressen, Gesundheitsdaten oder Ausweisnummern hinterlegen.
- Windows-Benutzerkonto und Sicherungsordner nur für berechtigte Beschäftigte zugänglich machen. Sicherungen auf einem Netzlaufwerk vor fremdem Zugriff schützen; selbst gespeicherte JSON-Dateien und alte Kopien im bisherigen Sicherungsordner von Hand entfernen.
- Nach **Abgeholt** oder **Zurückgeschickt** ist der Eintrag aus der aktiven Liste gelöscht. Die letzte automatische Sicherung kann ihn noch bis zur nächsten erfolgreichen Sicherung enthalten. Nach dem Einlesen einer alten Sicherung erledigte Pakete erneut löschen. Selbst exportierte Sicherungen werden nie automatisch entfernt.
- Alte unverschlüsselte Sicherungen und Kopien aus Versionen vor 1.7.0 nach der geprüften Übernahme von Hand löschen. Der Browser kann frühere unverschlüsselte Daten in Speicherresten behalten; für den Schutz solcher Altbestände ist ein geschützter PC wichtig.
- Die Ladenleitung muss Zweck und Rechtsgrundlage der Verarbeitung, Hinweise für Betroffene, Zugriffsrechte und eine passende Aufbewahrungsfrist festlegen. Das Programm kann diese organisatorischen Pflichten nicht selbst erfüllen. Windows 7 erhält keine regulären Sicherheitsupdates mehr; den Schwabacher PC möglichst auf ein unterstütztes Windows umstellen.

Die technische Prüfung und die offenen Punkte stehen in [DATENSCHUTZ.md](DATENSCHUTZ.md).

## Pflege der Dateien

Änderungen in Paketshop_Schwabach.html vornehmen. Im selben Ordner mit `python3 bauen.py` die Nürnberger Datei und beide Demos mit den Beispielen aus `demo.js` neu erzeugen und mit `node test.cjs` die Berechnungen prüfen. Mit `windows/bauen.sh` die .NET-Programme und die Starter neu bauen. Der .NET-Einstieg liegt in `windows/dotnet/build_mac.py`, der Starter in `windows/starter/`. Für den Starter ist Go 1.20 nötig; dessen Pfad bei Bedarf als `PAKETSHOP_GO120` setzen. Das Windows-Symbol liegt in `windows/fenster/icon.ico`. Die Versionsnummer steht in `VERSION`. Das Skript aktualisiert auch die Dateien im Ordner `Programme/`. Die früheren Go-App-Quellen unter `windows/` dienen nur noch zum Nachschlagen. Veröffentlicht wird mit `python3 veroeffentlichen.py` (Freigabe `docker` muss verbunden sein); mit `--github` zusätzlich auf der früheren GitHub-Seite, nötig, solange Geräte noch 1.7.2 oder älter haben. Jede Veröffentlichung installiert sich auf allen Geräten von selbst, vorher testen.
