# Changelog

## [0.10.8] - 2026-12-22

#### Hinzugefügt
- **Alle Pausen im Konverter entfernen (Audio)**: Im Audio-Bereich des Konverters steht jetzt das Werkzeug „Alle Pausen entfernen“ bereit. Es erkennt stille Abschnitte in der gesamten Audiodatei und schneidet sie mit einstellbarer Schwelle, Mindestdauer und einem kurzen Puffer um Sprache herum heraus; das Original bleibt dabei unverändert.
- **Pausen nachträglich in den Audio-Einstellungen entfernen & fortsetzen**: Direkt in den Audio-Einstellungen lässt sich nun eine bereits gespeicherte Aufnahme (MP3, WAV, FLAC) auf lange Pausen prüfen und im bekannten Zuschnitt-Bericht kürzen. Offene oder abgebrochene Zuschnitte bleiben zudem über einen Neustart hinweg erhalten und können dort mit einem Klick wieder geöffnet oder verworfen werden.
- **Nachvollziehbarere Protokolle beim Stille-Zuschnitt**: Start, Abschluss und eventuelle Fehler beim Analysieren und Kürzen von Pausen werden nun im Sitzungsprotokoll vermerkt, damit sich abgebrochene Läufe sofort erkennen lassen.

## [0.10.7] - 2026-12-12

#### Hinzugefügt
- **Getrennte Audioquellen für Bildschirm- und Kameraaufnahme**: In den Video-Einstellungen lassen sich nun direkt im Bereich „Bildschirm“ sowie im Bereich „Kamera“ jeweils bis zu 10 eigene Audioquellen (Mikrofone, Windows-Ausgänge/GoXLR und einzelne Programme) unabhängig voneinander festlegen und mischen.
- **Audioquellen-Auswahl im Einrichtungs-Assistenten**: Auch im Onboarding können jetzt direkt in den Schritten für Bildschirmaufnahme und Webcam & Kamera jeweils bis zu 10 Audioquellen eingerichtet werden; die Abschluss-Übersicht zeigt beide Bereiche getrennt an.

#### Behoben
- **Kein dunkler rechteckiger Rand bei der Kamera-Abfrage am Rad**: Beim Öffnen der Kamera-Abfrage vor einer Bildschirmaufnahme erscheint kein störender dunkler Rahmen mehr über dem Desktop.

## [0.10.6] - 2026-12-11

#### Hinzugefügt
- **Ordner als Schnellzugriff speichern & direkt öffnen**: Im Bereich „Dateien“ lassen sich neben einzelnen Dateien nun auch komplette Ordner auswählen, hinterlegen und per Klick direkt im Windows Explorer öffnen. Sowohl in den Einstellungen unter „Dateien & Dokumente“ als auch über das Plus-Menü im Rad stehen dafür getrennte Schaltflächen für Datei und Ordner bereit; eingefügte Ordnerpfade aus der Zwischenablage werden ebenfalls automatisch erkannt.

## [0.10.5] - 2026-11-29

#### Hinzugefügt
- **Interaktiver Einrichtungs-Assistent (Onboarding)**: Bei Erstinstallation oder Update führt ein 10-stufiger Assistent verständlich durch Tastenkürzel, Rad-Bedienung, Funktionen, Audio- und Video-Einstellungen (inklusive Live-Kameravorschau), Schnellstart-Inhalte, Radio, Konverter und Updates. Der Assistent lässt sich jederzeit später über „Allgemein → Einrichtungs-Assistent“ erneut öffnen oder beim Schließen auf den nächsten Start verschieben.
- **Modulare Plugin-Vorstellungen**: Neu eingeführte oder aktivierte Plugins (wie der Konverter) zeigen künftig eine kompakte Übersicht ihrer wichtigsten Funktionen direkt nach dem Start.
- **Kamera-Abfrage bei Bildschirmaufnahmen konfigurierbar**: Im Vorab-Dialog vor einer Bildschirmaufnahme lässt sich die gewählte Antwort („Mit Kamera“ oder „Ohne Kamera“) per Häkchen dauerhaft merken; in den Video-Einstellungen kann das Verhalten jederzeit wieder auf „Immer vorher fragen“ zurückgestellt werden.

## [0.10.4] - 2026-11-27

#### Hinzugefügt
- **Unbegrenzte Audioaufnahmen mit Live-Speicherung (MP3, FLAC & WAV)**: Audioaufnahmen sind nicht mehr auf 4 GB bzw. wenige Stunden begrenzt. MP3 und das neue verlustfreie Format FLAC werden direkt während der Aufnahme geschrieben und sind beim Stoppen ohne Wartezeit sofort gespeichert; auch WAV unterstützt jetzt Aufnahmen über 4 GB hinaus.
- **Stille-Zuschnitt mit Vorher-/Nachher-Bericht**: Wurde bei einer längeren Audioaufnahme viel Stille mitgeschnitten, zeigt Omega Orbit nach dem sicheren Speichern einen übersichtlichen Bericht mit ungeschnittener Länge, entfernbarer Stille und neuer Länge danach. Wahlweise lässt sich nur die Stille am Ende sofort abschneiden oder alle langen Pausen kürzen – standardmäßig als sichere Kopie oder direkt über dem Original (in den Audio-Einstellungen abschaltbar).
- **Lautlose Erinnerung bei laufender Audioaufnahme**: In den Audio-Einstellungen lässt sich ein Erinnerungsintervall (Aus, alle 30, 60 oder 120 Minuten) festlegen. Die Windows-Benachrichtigung erscheint komplett ohne Hinweiston, sodass kein Störgeräusch in laufende Aufnahmen gelangt; ein Klick öffnet direkt Omega Orbit.
- **Speicherplatz-Schutz bei langen Aufnahmen**: Fällt der freie Speicherplatz unter 10 GB, erscheint einmalig eine lautlose Warnung. Kurz bevor der Datenträger voll ist (unter 500 MB frei), beendet und sichert Omega Orbit die laufende Aufnahme automatisch sauber.

#### Geändert
- **MP3 als Standardformat für neue Installationen**: Neue Installationen starten mit dem kompakten, absturzsicheren Live-MP3-Format; bestehende gespeicherte Nutzer-Einstellungen bleiben unverändert erhalten, und zwischen MP3, FLAC und WAV kann jederzeit frei gewechselt werden.

#### Behoben
- **Keine störenden Hinweistöne während einer Audioaufnahme**: Warnmeldungen während aktiver Audioaufnahmen werden nun lautlos angezeigt, damit Windows-Töne nicht versehentlich mit aufgenommen werden.

## [0.10.3] - 2026-11-25

#### Behoben
- **Keine irreführende Warnung nach erfolgreicher Videoaufnahme**: Nach einer regulär gespeicherten Aufnahme erscheint keine Warnmeldung über aufbewahrte Quellsegmente mehr. Bei Einzelaufnahmen und aktivierter Aufräum-Option werden Zwischendateien direkt still entfernt; im Notfall (z. B. bei abgebrochenem oder fehlgeschlagenem Speichern) bleibt der Wiederherstellungshinweis erhalten.
- **Verständliche Meldung bei Problemen mit der Kameravorschau**: Wenn eine Kamera (z. B. virtuelle Kameras wie NVIDIA Broadcast) eine gewählte Auflösung oder Bildrate ablehnt oder belegt ist, zeigt Omega Orbit jetzt einen klaren deutschen Hinweis statt langer technischer Protokollzeilen.

## [0.10.2] - 2026-11-19

#### Hinzugefügt
- **Auf Zielgröße verkleinern oder aufteilen (Audio & Video)**: Im Konverter-Werkzeugfenster lässt sich für Audio- und Videodateien jetzt eine gewünschte Zielgröße in Megabyte festlegen. Reicht eine Qualitätsreduzierung bis zur gewählten Mindestqualität für eine einzelne Datei nicht aus, teilt Omega Orbit die Datei automatisch in gleich große Teile innerhalb der Wunschgröße auf; alternativ sind reines Aufteilen in Originalqualität oder reines Verkleinern in eine Datei wählbar.
- **Automatische Dateiübernahme in die Werkzeuge**: Wird eine Datei im Konverter-Rad abgelegt und anschließend „Werkzeuge“ geöffnet, springt der Arbeitsbereich direkt in die passende Kategorie und übernimmt die Datei automatisch.

#### Behoben
- **Sauberes Beenden ohne hängenbleibenden Hintergrundprozess**: Beim Schließen von Omega Orbit (insbesondere nach dem automatischen Speichern einer laufenden Aufnahme) beendet sich der Hintergrundprozess jetzt vollständig, sodass Konverter, Werkzeuge und Radio beim nächsten Start zuverlässig aktiv bleiben.
- **Verständliche deutsche Fehlermeldungen & sichtbare Rückmeldung bei „Werkzeuge“**: Laufzeitfehler im Konverter erscheinen im deutschen Interface nicht mehr auf Englisch, sondern mit klaren deutschen Hinweisen; schlägt das Öffnen der Werkzeuge fehl, wird dies nun sichtbar gemeldet statt still ignoriert.

## [0.10.1] - 2026-11-14

#### Hinzugefügt
- **Ordner & Bearbeiten direkt im Rad**: Für Apps, Lesezeichen und Dateien lassen sich Ordner jetzt auch direkt über das Plus-Menü im Rad anlegen. Über die neue Taste „Bearbeiten“ unter Plus/Minus oder durch Gedrückthalten auf einer Kachel startet der Wackelmodus, in dem sich Kacheln per Ziehen in Ordner einsortieren, über „Zurück“ wieder herauslegen, per Aufeinanderziehen zu einem neuen benannten Ordner verbinden und durch Seitenblättern während des Ziehens verschieben lassen.
- **Anpassbare Symbol- & Schriftgröße im Rad**: Unter „Darstellung & Radgröße“ stehen eigene Regler und Schnellauswahlen (70 % bis 180 %) samt Live-Vorschau bereit; wird das Rad kleiner eingestellt, schrumpfen große Symbole und Texte automatisch passend mit.
- **3-stufiges Startseiten-Layout & neuer Layout-Editor**: Apps, Lesezeichen und Dateien lassen sich gezielt auf Seite 1, nur auf Folgeseiten (ohne ungewolltes Nachrücken auf Seite 1) oder ins Untermenü legen. Die überarbeitete Kreis-Vorschau im Layout-Editor unterstützt direktes Verschieben per Maus, freies Platzieren von „Schließen“ auf Seite 1, Anheften einzelner Kacheln sowie das Ausblenden nicht benötigter Einträge.
- **Spiele-Launcher in der App-Suche**: Installierte Spiele von Steam, Epic Games, GOG Galaxy, Ubisoft Connect und Windows Store/Xbox sowie Spiele-Verknüpfungen erscheinen direkt in der App-Suche und lassen sich aus dem Rad starten.
- **Vordergrund-Verhalten konfigurierbar**: Unter „Verhalten & Steuerung“ gibt es die neue Option „Rad immer im Vordergrund“. Standardmäßig bleibt das Rad nur im Vordergrund, solange Omega Orbit aktiv ist, und tritt bei Screenshots oder beim Wechsel in andere Fenster automatisch zurück.

#### Geändert
- **Besser lesbare Kacheln & eigenes Konverter-Symbol**: Symbole und Beschriftungen im Rad sind standardmäßig größer dargestellt; der Konverter nutzt durchgehend ein eigenes Symbol ohne den bisherigen Format-Untertitel unter der Kachel.
- **Treffsichere App-Suche & klare Seitenanzeige**: Exakte Programmtreffer (z. B. der Steam-Client selbst) erscheinen in der App-Suche vor einzelnen Spielen; die Seitenanzeige in der Rad-Mitte zeigt bei mehreren Seiten auch in Apps, Lesezeichen und Dateien zuverlässig die aktuelle Seite an.

#### Behoben
- **Echte Spiele- und Verknüpfungssymbole**: Spiele und Desktop-Verknüpfungen zeigen im Rad und in der App-Suche ihre echten Symbole statt generischer Datei-Icons; bereits falsch zwischengespeicherte Symbole werden automatisch erneuert.
- **Dateidialoge & Screenshots wieder sichtbar**: Dateiauswahl-Fenster (im Rad und im Konverter) sowie Screenshot-Werkzeuge erscheinen sauber vor dem Rad; das Öffnen einer Dateiauswahl schließt das Rad dabei auch im Tastendruck-Modus nicht mehr vorzeitig.
- **Ordnerlöschen & aktives Konvertieren**: Beim Löschen eines Ordners im Rad bleiben die enthaltenen Einträge erhalten und wandern zurück auf die Hauptebene; laufende Konvertierungen werden beim Beenden geschützt berücksichtigt.

## [0.10.0] - 2026-11-13

#### Hinzugefügt
- **Konverter-Plugin**: Neues eigenständiges Plugin zum lokalen Umwandeln von Video-, Audio- und Bilddateien direkt über das Orbit-Rad – komplett offline auf dem eigenen Rechner.
- **54 Werkzeuge im Arbeitsbereich**: Zusätzliches Werkzeug-Fenster für Videoschnitt, Skalierung, Komprimierung, Wasserzeichen, Zusammenfügen und Teilen, Audiobearbeitung, Bildoptimierung, PDF-/Office-Dokumente mit Texterkennung (OCR für Deutsch und Englisch) sowie Archive.
- **Archivieren direkt im Rad**: Dateien ohne direktes Konvertierungsziel lassen sich im Rad unmittelbar als ZIP-, 7-Zip- oder (bei installiertem WinRAR) als RAR-Archiv packen; ein verständlicher Hinweis unter dem Rad erklärt den Vorgang.
- **Zielformate pro Kategorie konfigurierbar**: Unter „Plugins → Konverter“ lassen sich die angebotenen Zielformate für Video, Audio und Bild individuell ein- und ausblenden.
- **Automatische GPU- und Systembeschleunigung**: H.264-Videoumwandlungen nutzen automatisch verfügbare Hardware-Encoder (NVIDIA NVENC, Intel Quick Sync, AMD AMF), AAC-Audio nutzt unter Windows Media Foundation – jeweils mit automatischem CPU-Fallback bei Bedarf.

#### Geändert
- **Klare Rad-Steuerung & Seitenblättern**: Im Konverter-Rad liegen die Standardtasten fest oben im Norden (Schließen, Zurück, Abbrechen, Werkzeuge) und die Zielformate unten im Süden mit seitenweisem Blättern gemäß der eingestellten Kachelanzahl (`4`, `6` oder `8`).
- **Runde Ablagefläche & automatisches Zurücksetzen**: Das Drop-Feld nutzt den runden Innenbereich des Rads und setzt geladene Dateien beim Abschluss, Abbrechen oder Verlassen des Konverters automatisch zurück.
- **Fortschritt auf dem Regenbogenrand**: Laufende Umwandlungen zeigen Status und gemessenen Fortschritt direkt auf dem Regenbogenrand des Rads; laufende Aufnahmen und Updates bleiben geschützt.

## [0.9.1] - 2026-11-10

#### Geändert
- **Satellitenmodus als Standard**: Der Radio-Player und die Sendersuche docken nach der Installation standardmäßig mit leuchtender Verbindungsbrücke als Satelliten an das Orbit-Rad an.
- **Freies Bewegen**: Wird der Satellitenmodus deaktiviert, lassen sich Radio-Player und Sendersuche über die obere Griffleiste völlig frei auf dem Desktop platzieren, ohne starr vom Orbit-Rad mitgezogen zu werden.

#### Behoben
- **Fehlende Verbindungsbrücke**: Radio-Player und Sendersuche öffnen sich nicht mehr im starren Abstand ohne Brücke, sondern docken direkt als Satellit an oder bewegen sich frei.
- **Sendersuche-Ziehgriff**: Die Sendersuche behält auch im freien Modus ihre Griffleiste zum komfortablen Verschieben.

## [0.9.0] - 2026-11-10

#### Hinzugefügt
- **Radio-Plugin**: Neues eigenständiges Plugin für Internetradio direkt im Orbit-Rad.
- **Sendersuche & Vorschau**: Weltweite Radiosender nach Name, Genre, Land oder Beliebtheit durchsuchen und direkt per Klick vorhören.
- **Senderfavoriten im Rad**: Lieblingssender zur persönlichen Favoritenliste hinzufügen und direkt aus dem Orbit-Rad starten.
- **Satelliten-Player**: Kompakter Radio-Player, der sanft am Orbit-Rad andockt, mit gedrückter Maustaste um das Rad bewegt oder frei auf dem Desktop platziert werden kann.
- **Timeshift-Puffer**: Bis zu 3 Minuten Puffer zum flexiblen Vor- und Zurückspringen im laufenden Radioprogramm sowie Sofort-Rückkehr zu LIVE.
- **Song-Erkennung & Export**: Erkennt laufende Musiktitel aus dem Radiostream und speichert beliebige Songs mit einem Klick verlustfrei als Audiodatei.
- **Radio-Aufnahme**: Komplette Radiosendungen mitschneiden und wahlweise als Original-Stream, MP3, WAV oder FLAC abspeichern.
- **Eigenes Audio-Ausgabegerät**: Der Radio-Player kann auf ein separates Audiogerät gelegt werden (z. B. GoXLR Music-Kanal oder Kopfhörer), ohne andere Systemsounds zu verändern.
- **Lautstärkeregelung per Mausrad**: Durch Scrollen über dem Lautstärkeregler lässt sich die Lautstärke in 10%-Schritten (oder feinen 2%-Schritten mit Umschalttaste) anpassen.
- **Reaktiver Beat-Puls**: Optionaler Regenbogen-Puls am Rahmen des Players, der synchron zum Rhythmus der Musik leuchtet.
- **Detaillierte Sitzungsprotokolle**: Umfassende Protokollanzeige in den Einstellungen mit farbigen Zähler-Badges für Info, Warnungen und Fehler.

#### Geändert
- **Aufnahme-Sicherheit**: Stoppen und Speichern von Aufnahmen schlagen auch bei unerwartetem Ausfall einzelner Audioquellen nicht mehr fehl.
- **Sicheres Speichern**: Bestätigte Zielaufnahmen werden über geschützte Zwischenkopien ersetzt, um Datenverlust bei vollen Datenträgern auszuschließen.
- **Datenschutz in Protokollen**: Persönliche Benutzerpfade und Zugangsdaten werden in allen Fehlerprotokollen automatisch unkenntlich gemacht.

#### Behoben
- **Satelliten-Verzögerung**: Der Radio-Player und die Sendersuche folgen dem Verschieben des Orbit-Rads jetzt nahtlos ohne Verzögerung.
- **Fenstergröße der Sendersuche**: Die Sendersuche öffnet sich zuverlässig in fester Größe, ohne sich unbeabsichtigt aufzuschaukeln.
- **Play/Pause-Umschaltung**: Der Play/Pause-Button schaltet beim Pausieren und Fortsetzen sofort synchron zwischen Play- und Pause-Symbol um.
- **Höhe des Radio-Players**: Das Player-Fenster passt seine Höhe beim Öffnen der Titelliste automatisch an, sodass alle Bedienelemente bedienbar bleiben.

## [0.8.15] - 2026-11-08

#### Hinzugefügt
- **Videoaufnahme**: Bildschirm-, Kamera- und Overlay-Aufnahmen sind jetzt verfügbar. Systemton, Mikrofon und weitere Geräte oder Apps lassen sich gemeinsam aufnehmen.
- **Kamera-Vorschau in groß**: Die Kameraeinstellungen lassen sich in einer großen Vorschau bearbeiten. Zwischen dem Overlay in der Bildschirmaufnahme und einer reinen Kameraansicht kann direkt umgeschaltet werden.
- **Aufnahme mit oder ohne Kamera**: Beim Start einer Bildschirmaufnahme im Rad lässt sich vorher festlegen, ob die Kamera eingeblendet wird. Die Auswahl gilt auch für die Einstellungen.
- **Kompakte Zahlenfelder**: Kameraposition, Größe, Ausschnitt und Synchronisation lassen sich präzise mit Zahlenfeldern und Plus/Minus-Tasten einstellen. Gedrückthalten wiederholt die Änderung.

#### Geändert
- **Video-Einstellungen neu organisiert**: Klare Bereiche für Bildschirm, Audio, Qualität, Format, Speichern und Kamera. Aufgeräumte Karten, besserer Kontrast und besser lesbare Schrift.
- **Kamera-Overlay**: Die Kamera lässt sich frei positionieren, skalieren, zuschneiden und als Rechteck, abgerundetes Rechteck, Kreis oder eigene PNG-Maske einblenden.
- **Getrennte Anzeigegrößen**: Die Größe im Bildschirm-Overlay und in der reinen Kamera-Vorschau sind unabhängig einstellbar.
- **Kamera-Synchronisation**: Die Kamera-Latenz im Overlay wird automatisch ausgeglichen, damit Kamerabild und Stimme zusammenpassen.

#### Behoben
- **Ton und Bild starten synchron**: Bildschirm-, Kamera- und Audioaufnahmen beginnen jetzt gemeinsam; der Ton läuft nicht mehr voraus.
- **Kamera-Overlay erscheint zu spät**: Das Kamerabild im Overlay wird um die gemessene Verzögerung ausgeglichen.
- **Kamera-Vorschau setzt aus**: Doppelte Vorschauverbindungen wurden entfernt; die Vorschau läuft stabiler.
- **Große Kameraansicht springt**: Kein Scrollen und kein Springen mehr beim Wechsel zwischen Overlay und reiner Kameraansicht.
- **Kamera-Zuschnitt und Maske**: Der Zuschnitt verändert nicht mehr die Maske; das Kamerabild wird vor der Maske beschnitten.

## [0.8.14] - 2026-11-06

#### Hinzugefügt
- **Aufgeräumte Seitenleiste**: Die Einstellungen sind jetzt in die Bereiche „Rad & Allgemein“ und „Inhalte“ gegliedert. Beide Bereiche lassen sich unabhängig auf- und zuklappen, mehrere können gleichzeitig offen bleiben.
- **Direkte Sprünge**: Ein Klick auf einen Eintrag in der Seitenleiste öffnet sofort die passende Einstellungsseite beziehungsweise den passenden Unterbereich.
- **Passende Fensterbreite**: Das Einstellungsfenster passt seine Breite automatisch so an, dass alle Reiter sichtbar sind – ohne manuelles Ziehen oder horizontales Scrollen.

#### Geändert
- **Rad-Layout unter „Rad & Allgemein“**: Die Anordnung der Rad-Kacheln ist jetzt unter „Rad & Allgemein → Rad-Layout“ zu finden statt unter Plugins.
- **Plugins als ein Eintrag**: In der Seitenleiste gibt es nur noch „Plugins“. Plugin-Verwaltung, Audio & Quellen und Video & Aufnahmen sind als Reiter innerhalb der Plugins-Seite angeordnet.
- **Schnellerer App-Starter**: Beim Öffnen des App-Starters friert die Anwendung nicht mehr ein; installierte Apps werden im Hintergrund eingelesen.

#### Behoben
- **Unnötige Lücke in der Seitenleiste**: Der Plugins-Eintrag steht jetzt direkt unter „Hilfe & Protokoll“ statt mit großem Abstand am unteren Rand.

#### Entfernt
- **Hinweis zur Rad-Kapazität**: Der erklärende Kasten im App-Starter wurde entfernt; die Seite beginnt direkt mit den konfigurierten Apps.

## [0.8.13] - 2026-11-06

#### Hinzugefügt
- **Plugin-Verwaltung**: In den Einstellungen lassen sich Funktionen wie die Audioaufnahme bequem ein- und ausschalten. Der neue Bereich „Plugins“ steht ganz unten in der Seitenleiste; die zugehörigen Einstellungen erscheinen direkt darunter.
- **Eigenes Rad-Layout**: Die Reihenfolge der Kacheln und ihre Verteilung auf die Seiten des Orbit-Rads lassen sich frei anpassen. „Standard wiederherstellen“ setzt alles zurück.

#### Geändert
- **Aufnahme als eigenständige Funktion**: Die Audioaufnahme ist jetzt als Plugin organisiert und kann unabhängig verwaltet werden. Die Videoaufnahme ist für eine spätere Version vorbereitet, in 0.8.13 aber standardmäßig deaktiviert.
- **Aufgeräumte Einstellungen**: Der Plugins-Bereich steht am Ende der Einstellungen; die zugehörigen Unterbereiche erscheinen nur, wenn die Funktion aktiviert ist.

#### Behoben
- **Leere Aufnahme-Kachel**: Wenn Audio- und Videoaufnahme beide deaktiviert sind, wird die Aufnahme-Kachel vollständig aus dem Rad entfernt statt als leerer Eintrag stehen zu bleiben.

## [0.8.11] - 2026-11-04

#### Hinzugefügt
- **Kameraränder zuschneiden**: Linker, rechter, oberer und unterer Rand lassen sich separat entfernen, ohne den übrigen Bildinhalt zu vergrößern.

#### Geändert
- **Übersichtliche Kameraeinstellungen**: Kameraauswahl nur noch im Kamera-Reiter; Darstellung, Zuschnitt, Anzeige und Satellit sind in aufklappbare Bereiche gegliedert.
- **Einheitliches Aufnahmesymbol**: Ein roter Punkt mit weißem REC kennzeichnet die Aufnahme unabhängig von der Aufnahmeart. Interne Symbole sind farbig gestaltet.

#### Behoben
- **Bildschirmzuordnung**: Kleine Rundungsabweichungen bei Bildschirmgrößen verhindern die Auswahl des passenden Monitors nicht mehr.

## [0.8.10] - 2026-11-04

#### Hinzugefügt
- **Mehrere Audioquellen für Videoaufnahmen**: Bis zu 20 Geräte und Apps lassen sich auswählen und mit eigener Lautstärke zusammenmischen.
- **Audioformate einstellen**: MP3-Bitrate sowie Abtastrate und Kanäle sind wählbar; WAV unterstützt zusätzlich 16 und 24 Bit.
- **Mauszeiger aufnehmen**: Der Mauszeiger lässt sich für Bildschirmaufnahmen ein- oder ausschalten.

#### Geändert
- **Übersichtlichere Hilfe und Updates**: Feedback und Support befinden sich bei Hilfe und Protokoll. Update-Einstellungen und Status sind untereinander angeordnet.
- **Aufnahme-Einstellungen**: Audio- und Videoaufnahme haben getrennte Speicherorte und jeweils passende Formateinstellungen.

#### Behoben
- **Mauszeiger bei Bildschirmaufnahmen**: Die Bildschirmaufnahme verwendet einen anderen Aufnahmeweg, um Cursorflackern zu vermeiden und den Mauszeiger weiterhin aufzuzeichnen.
- **Kameravorschau**: Fehler beim Kamerazugriff werden angezeigt und die Vorschau kann erneut geladen werden.
- **Ordnerauswahl**: Der Dialog öffnet sich beim eingestellten Aufnahmeordner.

## [0.8.8] - 2026-11-03

#### Geändert
- **Übersichtliche Aufnahme-Einstellungen**: Quellen, Audio, Video, Formate, Speicherorte und Kamera sind in eigenen Reitern angeordnet.
- **Getrennte Aufnahmeordner**: Für Audio- und Videoaufnahmen lassen sich separate Speicherorte wählen. Der bisherige Ordner wird zunächst für beide übernommen.

#### Behoben
- **Kameravorschau wieder sichtbar**: Die Live-Vorschau wird in den Kamera-Einstellungen wieder angezeigt und beim Verlassen des Kamera-Reiters freigegeben.
- **Kamera-Satellit nur bei Bedarf**: Der Satellit erscheint ausschließlich bei laufender oder pausierter Kameraaufnahme beziehungsweise Bildschirmaufnahme mit Kamera und aktivierter Satellitenanzeige.
- **Orbit bis an die Taskleiste bewegen**: Das sichtbare Rad und ein aktiver Kamera-Satellit lassen sich direkt bis an die Taskleiste verschieben, ohne sie zu überdecken.

## [0.8.7] - 2026-11-03

#### Geändert
- **Frei verschiebbare Hinweisfenster**: Fehler- und Benachrichtigungsdialoge können nun frei mit der Maus auf dem Bildschirm und über mehrere Monitore hinweg verschoben werden.
- **Sicherer Erhalt von Originalaufnahmen**: Beim Umwandeln von MKV- in MP4-Dateien wird die Originalaufnahme vor dem Löschen auf Vollständigkeit aller Spuren geprüft und bei Unstimmigkeiten sicher auf der Festplatte behalten.
- **Zuverlässige Update-Prüfsummen**: Der integrierte Updater gleicht heruntergeladene Aktualisierungen noch robuster mit den veröffentlichten Prüfsummen ab und schützt zuverlässig vor unvollständigen Downloads.

#### Behoben
- **Kamera-Konflikte zwischen Vorschau und Aufnahme behoben**: Die Kamera-Vorschau in den Einstellungen und der Kamera-Satellit am Rad können nun zeitgleich mit Videoaufnahmen aktiv sein, ohne dass die Webcam als belegt gemeldet wird.
- **Schutz laufender Aufnahmen vor Kamerawechsel**: Ein Gerätewechsel der Kamera in den Einstellungen ist während einer aktiven Aufnahme gesperrt, um Abbrüche zu verhindern.
- **Audio bei Videoaufnahmen**: Die Verarbeitung beim Start und Beenden von Videoaufnahmen wurde stabilisiert.
- **Erhalt von Videosegmenten bei unerwarteten Abbrüchen**: Bricht eine Videoaufnahme unerwartet ab, bleiben alle bis dahin aufgezeichneten Segmente sicher auf dem Datenträger erhalten.

## [0.8.6] - 2026-11-03

#### Hinzugefügt
- **H.265 / HEVC-Video-Encoder**: Unterstützung für moderne H.265 / HEVC-Hardware-Beschleunigung (NVIDIA NVENC, Intel Quick Sync, AMD AMF) und CPU-Encoding für kleinere Videodateien bei gleicher Bildqualität.
- **Kamerabild-Zoom und Bildausschnitt**: In den Video-Einstellungen kann das Kamerabild vergrößert und der Bildausschnitt horizontal sowie vertikal verschoben werden, um den gewünschten Bereich exakt einzupassen.
- **Größe und Position des Kamera-Blobs einstellbar**: Neue Schieberegler in den Video-Einstellungen ermöglichen die präzise Anpassung der Blob-Größe und des Winkels am Orbit-Rad.

#### Geändert
- **Klick-Durchlässigkeit um das Orbit-Rad**: Transparente Bereiche außerhalb des Rads und des Kamera-Blobs lassen Mausklicks ungehindert durch, sodass dahinterliegende Fenster und der Desktop direkt bedienbar bleiben.
- **Exakter Andock-Abstand zu den Einstellungen**: Das Orbit-Rad dockt nun mit einem sauberen, gleichmäßigen 16-Pixel-Abstand direkt an das Einstellungsfenster an.
- **Vergrößerte Hinweisfenster**: Fehlermeldungen und Systemhinweise werden nun in einem größeren, scrollbaren Dialogfenster über dem gesamten Bildschirmbereich dargestellt.

#### Behoben
- **Dauerhafte Kamera-Einblendung behoben**: Das Kamerabild am Rad erscheint nun ausschließlich während einer aktiven Kameraaufnahme und wird nach dem Beenden automatisch geschlossen.
- **Live-Vorschau statt Aufnahmezeit im Kamera-Blob**: Während der Aufnahme zeigt der Kamera-Blob das echte Kamerabild anstelle des statischen Aufnahmehinweises.
- **Abschneiden des 16:9-Kamerabilds bei 3 Uhr und 9 Uhr**: Im Querformat wird das Kamerabild auch an den seitlichen Rändern des Rads nicht mehr abgeschnitten.
- **Pufferüberläufe und Aufnahmeabbrüche**: Unerwartete Signal-Abbrüche bei gleichzeitiger Kamera- und Bildschirmaufnahme durch zu kleine Audiopuffer wurden behoben.
- **Wiederherstellung des eingeklappten Rads**: Wurde das Rad eingeklappt, lässt es sich nun jederzeit zuverlässig über das globale Tastenkürzel oder das Taskleistensymbol wieder öffnen.

## [0.8.5] - 2026-11-03

#### Behoben
- **Build- und Release-Pipeline stabilisiert**: Ein Fehler im automatisierten Paketierungsprozess wurde behoben, sodass alle Verbesserungen der Version 0.8.4 (orbitaler Kamera-Blob, Hardware-Exklusivität für Webcams und stabiler Fensterfokus) nun zuverlässig über den Updater bereitstehen.

## [0.8.4] - 2026-11-02

#### Hinzugefügt
- **Orbitaler Kamera-Blob am Orbit-Rad**: Die Live-Kameravorschau dockt nun direkt am Orbit-Rad an und kann mit der Maus stufenlos 360° um das Rad herum positioniert werden.
- **Wählbare Kameraform (16:9 oder Kreis)**: Der Kamera-Blob kann wahlweise im 16:9-Kinoformat oder als kompakter runder Kreis angezeigt werden.
- **Einklapp-Modus für das Orbit-Rad**: Ein Klick auf „Schließen“ blendet das Rad aus und lässt auf Wunsch nur die schwebende Kamera auf dem Desktop zurück.
- **Kamerabild in Bildschirmaufnahmen verbergen**: Ist „Orbit in Bildschirmaufnahmen ausblenden“ aktiv, bleibt auch der angedockte Kamera-Blob für die Aufnahme unsichtbar.

#### Behoben
- **Aufnahmeabbrüche bei Kamera- und Bildschirmaufnahme**: Konflikte beim gleichzeitigen Zugriff auf die Webcam („Device in use“) und daraus resultierende FFmpeg-Abbrüche (SIGTERM) wurden vollständig behoben.
- **Unerwünschte Fensterverschiebung bei Discord und Spotify**: Maximierte Anwendungsfenster behalten ihre Vollbild-Position und werden beim Klick im Orbit-Rad nicht mehr um 10 % nach unten und zur Seite verschoben.

## [0.8.3] - 2026-11-02

#### Hinzugefügt
- **Orbit in Bildschirmaufnahmen ausblenden**: In den Video-Einstellungen kann festgelegt werden, dass das Orbit-Rad während der Aufnahme unsichtbar bleibt und nicht im fertigen Video erscheint.
- **Schwebende Kamera-Live-Vorschau**: Das eigene Kamerabild kann während der Aufnahme als schwebender Kreis oder Rahmen direkt auf dem Desktop eingeblendet werden.
- **Kamera-Ausschnitt und Zoom (100 % – 300 %)**: In den Video-Einstellungen kann der Bildausschnitt der Kamera per Schieberegler stufenlos herangezoomt werden, um z. B. nur das Gesicht zu zeigen.
- **Kamera-Vorschau per Maus verschieben**: Die Position der Kameraeinblendung lässt sich in der Einstellungsvorschau nun bequem per Drag & Drop mit der Maus an die gewünschte Stelle ziehen.
- **Direkte MP4-Aufnahme**: Bei Auswahl des MP4-Formats wird direkt als MP4 aufgezeichnet, ohne Zwischenschritt und ohne doppelte Restdateien.

#### Behoben
- **Kamera-Pufferüberlauf bei Auslastung**: Abbrüche bei gleichzeitiger Kamera- und Bildschirmaufnahme durch zu kleine Echtzeit-Eingangspuffer behoben.
- **Lippensynchronität bei Videoaufnahmen**: Bild und Ton bleiben nun auch bei dropped Frames und schwankenden Systemlasten dauerhaft synchron.
- **Fensterfokus bei Spotify und Discord**: Minimierte Fenster bleiben beim Klick im Orbit-Rad nun dauerhaft im Vordergrund geöffnet und schließen sich nicht mehr sofort wieder.
- **Berechtigungsdialoge unter Windows**: UAC-Berechtigungsabfragen führen nicht mehr zum Abbruch der Videoaufnahme; die Aufnahme pausiert sicher und setzt sich nahtlos fort.
- **Löschen der Quelldatei beim Umpacken**: Wenn das automatische Löschen der MKV-Quelldatei nach erfolgreichem MP4-Umpacken aktiviert ist, wird die Quelldatei nun zuverlässig entfernt.

## [0.8.2] - 2026-11-02

#### Hinzugefügt
- **Bereits laufende Apps in den Vordergrund holen**: Klickt man im Orbit-Rad auf eine bereits geöffnete Anwendung (z. B. Spotify oder Discord), wird das vorhandene Fenster sofort wiederhergestellt und in den Vordergrund geholt, statt eine zweite Instanz zu starten.

#### Geändert
- **Rad beim App-Start immer ausblenden**: Das Orbit-Rad schließt sich beim Starten einer Anwendung nun zuverlässig in allen Schließ-Modi, auch wenn „Dauerhaft geöffnet bleiben“ aktiv ist.

#### Behoben
- **Fehlende App-Symbole im App-Starter**: Symbole für Microsoft-Store-Apps (wie Spotify), Squirrel-Anwendungen (wie Discord), Steam-Spiele und Windows-Systemwerkzeuge werden nun vollständig erkannt und angezeigt.

## [0.8.1] - 2026-11-02

#### Hinzugefügt
- **Aufnahme-Einstellungen im Rad**: Eine neue Kachel im Aufnahmemenü öffnet direkt die Video- und Aufnahmeeinstellungen an der richtigen Stelle.
- **Erweiterte Video-Optionen**: Zusätzliche Auflösungen (4K UHD, 1440p QHD, 480p SD) und Bildraten (24 FPS, 120 FPS) sowie verständliche Erklärungen zu Encodern und Qualitätsstufen ergänzt.

#### Geändert
- **Integrierte Hinweis- und Fehlermeldungen**: Meldungen zur Aufnahme erscheinen nun als verschiebbares Fenster direkt im Vordergrund vor dem Orbit-Rad statt als verdeckter Systemdialog.

#### Behoben
- **Start der Bildschirm- und Kameraaufnahme**: Abbrüche beim Starten von Videoaufnahmen mit mehreren Monitoren, aktiven Kameravorschauen oder langsamer initialisierenden Kameras behoben.
- **Automatische Kameraauswahl**: Beim Start einer Kameraaufnahme ohne vorherige Auswahl wird nun automatisch die erste verfügbare Kamera genutzt.

## [0.8.0] - 2026-11-02

- Bildschirm- und Webcam-Aufnahme: Bildschirme und Fenster direkt über das Orbit-Rad aufzeichnen, synchron mit Systemton und Mikrofon.
- Smarte Kamera-Einblendung: Bild-in-Bild-Webcam mit kreisförmiger, abgerundeter oder eigener Maskenform direkt im Video platzieren.
- Hardware-beschleunigte Videoaufnahme: Automatische Erkennung und Nutzung von NVIDIA NVENC, Intel QuickSync und AMD AMF für flüssige Aufnahmen in 1080p bei 60 FPS.
- Verlustfreies MP4-Remuxing: Robuste MKV-Aufnahmen direkt nach der Aufnahme oder später in den Einstellungen sicher in MP4 umpacken.
- Visueller Fortschrittsring: Der Regenbogenrand am Orbit-Rad zeigt den Status beim Umpacken und Konvertieren von Aufnahmen live an.

## [0.7.1] - 2026-11-02

- Tastenkürzel zum Öffnen des Orbit-Rads in den Einstellungen anpassbar gemacht.
- Darstellung der Versionshinweise im Update-Fenster korrigiert.

## [0.7.0] - 2026-11-02

- Smarter App-Katalog im Rad: Beim Klick auf das Plus-Symbol im Apps-Menü steht nun eine durchsuchbare Liste aller installierten Windows-Programme bereit, über die sich Anwendungen mit einem Klick und Original-Symbol hinzufügen lassen.
- Zuverlässiger Start geschützter Windows-Tools: Der Task-Manager und andere Systemprogramme lassen sich nun fehlerfrei über das Rad starten.
- Verbesserte Dateidarstellung: Längere Dateinamen brechen sauber zweizeilig um, ein Tooltip zeigt den vollständigen Pfad und Dateien erhalten automatisch das Symbol des im System verknüpften Standardprogramms (z. B. Mediaplayer für Videos).
- Volle Bedienbarkeit während Aufnahmen: Apps, Dateien und Lesezeichen können nun auch während einer laufenden Audioaufnahme im Rad verwaltet werden, ohne vom Aufnahmestatus verdeckt zu werden.
- Fensterverschiebung beim Speichern: Das Orbit-Rad kann nun auch während der Konvertierung und Speicherung von Aufnahmen frei am Mittelbereich verschoben werden.
- Fehler- und Hinweismeldungen werden nicht mehr am unteren Fensterrand abgeschnitten.

## [0.6.1] - 2026-11-01

- Darstellung beim schnellen Hinzufügen von Dateien und Apps korrigiert.
- Wackelanimation und Entfernen-Schaltfläche im Bearbeitungsmodus verbessert.

## [0.6.0] - 2026-11-01

- Eigene Bereiche für Lesezeichen und Dateien: Neben installierten Apps können nun auch Web-Lesezeichen und Dateien direkt im Orbit-Rad sowie in den Einstellungen verwaltet und im Standardbrowser bzw. der Standardanwendung geöffnet werden.
- Schnelles Verwalten im Rad: Über ein Plus- und Minus-Symbol in der Radmitte können Elemente direkt angelegt (auch per Klick aus der Zwischenablage) oder im iOS-Wackelmodus per Lösch-Knopf entfernt werden.
- Symboldarstellung korrigiert: Das echte Programmsymbol von Brave sowie das authentische Aktivitätssymbol des Windows Task-Managers werden nun zuverlässig angezeigt.

## [0.5.9] - 2026-11-01

- Erweiterte Download-Anzeige im Rad: Die Radmitte zeigt während des Updates neben Prozentwerten nun auch die aktuelle Download-Geschwindigkeit, die verbleibende Restzeit und das übertragene Datenvolumen live an.

## [0.5.8] - 2026-11-01

- Kacheln im Orbit-Rad lückenlos verbunden und den Wechsel der Beschriftung geglättet.
- Feedback-Versand und Schutz persönlicher Angaben in Protokollen verbessert.
- Fehler beim erneuten Start abgebrochener Update-Downloads behoben.
- App-Starter für Skripte verbessert.

## [0.5.7] - 2026-11-01

- Rad-Verschiebung bei Windows-Skalierung stabilisiert.
- Update-Downloads und Feedback-Übermittlung zuverlässiger gemacht.
- Fehlererkennung beim App-Start verbessert und Changelogs in der App ergänzt.

## [0.5.6] - 2026-11-01

- Download-Fortschritt nach dem Schließen des Update-Fensters im Rad anzeigen.
- Automatische Update-Prüfung beim Öffnen des Rads und im Hintergrund ergänzt.

## [0.5.5] - 2026-11-01

- Verschieben und Andocken des Rads sowie Monitorwechsel verbessert.
- App-Starter in den Einstellungen übersichtlicher gemacht.

## [0.5.4] - 2026-11-01

- Originale Windows-Programmsymbole für den App-Starter ergänzt.
- Update-Hinweise und Zusammenspiel von Rad und Einstellungen verbessert.

## [0.5.3] - 2026-11-01

- Blättern über die Radmitte, App-Umbenennung und weitere Darstellungsoptionen ergänzt.

## [0.5.2] - 2026-11-01

- Verschieben des Rads, Positionierung und Dateiauswahl für Apps ergänzt und verbessert.

## [0.5.1] - 2026-11-01

- Fehler beim Start des App-Starters behoben.

## [0.5.0] - 2026-11-01

- App-Starter, mehrere Radseiten und anpassbare Kachelanzahl ergänzt.
- Sitzungsprotokolle und Feedback-Bereich hinzugefügt.

## [0.4.2] - 2026-11-01

- Neues Omega-Orbit-Symbol für Anwendung und Infobereich ergänzt.

## [0.4.1] - 2026-11-01

- Fortschritt beim Herunterladen, Umwandeln und Speichern direkt am Rand des Orbit-Rads anzeigen.

## [0.4.0] - 2026-11-01

- Neues Update-Fenster direkt über das Orbit-Rad öffnen.
- Versionshinweise während und nach dem Herunterladen übersichtlicher anzeigen.
- Update-Ansicht in den Einstellungen verbessert.

## [0.3.0] - 2026-11-01

- Fortschritt beim Umwandeln und Speichern von Aufnahmen anzeigen.
- Fehler beim mehrfachen Beenden einer Aufnahme behoben.
- Updates direkt über das Orbit-Rad prüfen und herunterladen.
- Audio-Einstellungen übersichtlicher gestaltet und Hilfe und Protokoll ergänzt.
- Fehler beim Windows-Autostart behoben.

## [0.2.0] - 2026-11-01

- Omega Orbit öffnet sich per Tastenkürzel direkt am Mauszeiger.
- Audio aus mehreren Quellen gleichzeitig aufnehmen und in einer Datei speichern.
- Aufnahmeformat WAV oder MP3 in den Audio-Einstellungen oder direkt im Audio-Rad wählen.
- Gespeicherte Aufnahmen über das Audio-Rad im Explorer finden.
- Aufnahmeordner, Sprache, Radgröße und Windows-Start einstellen.
- Updates direkt in Omega Orbit herunterladen und installieren.
