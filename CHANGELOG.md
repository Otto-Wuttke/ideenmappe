# Änderungen

## 1.0.16 Beta – 22. Dezember 2026

- Maus wie im CAD: Das Mausrad zoomt an der Mausposition, mit gedrückter mittlerer Taste wird verschoben (das Autoscrollen des Browsers ist dabei abgeschaltet). ⇧ + Mausrad verschiebt seitwärts. Ein Trackpad bleibt wie gewohnt: zwei Finger verschieben, Zusammenziehen zoomt – die App erkennt am Rad-Signal, ob Maus oder Trackpad.

## 1.0.15 Beta – 18. Dezember 2026

- Objekte kopieren und in ein anderes Board einfügen: ⌘C/⌘X/⌘V (Strg am PC) oder am iPad „Kopieren“ in der Leiste und im Ziel-Board der Einfügen-Knopf → „… kopierte Objekte einfügen“. Verbindungen, Führungslinien und angeheftete Skizzen kommen mit; im anderen Board landet die Kopie in der Bildmitte, im selben Board leicht versetzt. Die Ablage bleibt auch nach dem Neuladen erhalten.

## 1.0.14 Beta – 17. Dezember 2026

- Neuer Umschalter im Werkzeugrad: **Handgezeichnet / Exakt**. „Exakt“ zeichnet Linien, Rechtecke, Ellipsen, Splines, Bögen und Lineal-Striche als saubere Konstruktionslinie – gleichmäßig dick, scharfe Ecken, bei jeder Zoomstufe gleich. Sind beim Umschalten Formen markiert, werden sie mit umgestellt. Freihandstriche bleiben immer handgezeichnet.

## 1.0.13 Beta – 17. Dezember 2026

- Auswahlrahmen einheitlich: immer dünn gestrichelt, ob ein Objekt oder mehrere markiert sind. Bei mehreren Objekten erscheint nur noch der gemeinsame Rahmen um alle, ohne Einzelrahmen.
- Raster-Modus: Beim Hineinzoomen zeigt das Raster feinere Linien (ab etwa 300 % ein Fünftel des Abstands). Eingerastet wurde aber weiter nur auf das grobe Raster, also auf jede fünfte sichtbare Linie – Bilder und Texte sprangen dadurch sichtbar. Jetzt rasten Verschieben, Neuanlegen, Formen, Spline-Punkte und Bogenlehre immer auf die Linien ein, die gerade zu sehen sind.

## 1.0.12 Beta – 17. Dezember 2026

- Versionsinfo unten in der Hilfe: Versionsnummer, Datum, wo gespeichert wird (eigener Server, Claude oder nur dieser Browser) und Lizenz. Der Server meldet seine Version mit; läuft dort eine neuere als die geöffnete Seite, erscheint ein Hinweis zum Neuladen.

## 1.0.11 Beta – 17. Dezember 2026

- Zoomen und Verschieben mit vielen markierten Strichen ruckelt nicht mehr: Die Rahmen der markierten Objekte sind ein einziger SVG-Pfad statt je eines Kastens, werden beim Zoomen nicht neu gebaut, und bei großen Auswahlen folgen die Anfasser erst, wenn die Bewegung ruht. Die Auswahl wird nicht mehr für jedes Objekt einzeln in der ganzen Liste gesucht. Gemessen bei 1500 markierten Strichen: 60 Zoomschritte 10 s → 2,2 s, also so schnell wie ohne Auswahl.

## 1.0.10 Beta – 15. Dezember 2026

- Schneller bei vielen Strichen: Der Rückgängig-Verlauf hielt bis zu 120 vollständige Kopien des Boards im Speicher und hat sie nach jedem Strich alle neu durchgerechnet (bei 1500 Strichen rund 7 Sekunden und 200 MB). Jetzt teilen sich die Schritte alles Unveränderte – etwa 2 MB, gespeichert wird in rund 30 ms. Gespeicherte Verläufe bleiben gültig.
- Der gerade entstehende Strich liegt auf einer eigenen Ebene, damit der Browser beim Zeichnen nicht alle vorhandenen Striche neu malen muss. Beim Neuzeichnen werden nur noch geänderte Striche angefasst.

## 1.0.9 Beta – 7. Dezember 2026

- Pfeile an Linien: Strich auswählen, in der Leiste „—“ (ohne), „—▶“ (am Ende), „◀—“ (am Anfang) oder „◀▶“ (beide). Gilt für alle Striche – Linie, Spline, Bogen, Freihand, mehrere gleichzeitig. Die Spitze wächst mit der Strichstärke und folgt der Richtung am Kurvenende; erscheint auch im Export.
- Pfeilformen: Dreieck, offene Spitze, Punkt, Kreis und Schrägstrich (wie in der Bemaßung). Wählbar in der Leiste neben der Pfeilrichtung; eine Form zu wählen setzt bei Strichen ohne Pfeil gleich einen am Ende.
- Neue Zeichenhilfe **Spline** im Werkzeugrad: Punkte antippen, die Kurve folgt live (mit Pencil- oder Mausvorschau zum nächsten Punkt). Zwei Arten, durch nochmaliges Antippen des Knopfs umschaltbar: „Spline“ läuft genau durch die Punkte (zentripetaler Catmull-Rom, ohne Schlaufen), „B-Spline“ wird gemittelt – die Punkte ziehen die Kurve nur an. Fertig mit Tipp auf den letzten Punkt oder Enter, Tipp auf den ersten Punkt schließt die Kurve, ⌫ entfernt den letzten Punkt, Esc bricht ab. Rastet im Raster-Modus ein, zeigt Punktzahl und Länge.
- Punkte: Antippen oder ein ganz kurzer Strich wird ein runder Punkt in Pinselgröße – kein großer, schiefer Fleck mehr durch Druckspitzen des Pencils. Gilt auch für schon gezeichnete Punkte.
- Neues Stiftgefühl (zum Ausprobieren, umschaltbar): Was schon gezeichnet ist, bleibt liegen und wird nicht mehr nachträglich verschoben; kein gerades Stück mehr zwischen Linie und Stiftspitze. Langsame Bewegungen werden stärker geglättet (Regler „Glättung“), schnelle kaum. Das Zittern beim Aufsetzen wird ignoriert, beim Abheben läuft die Linie weich bis zum Endpunkt. Höchstens ein Neuzeichnen pro Bildschirmbild. Umschalten in der Stiftart-Bibliothek: „Stiftgefühl: Neu / Bisher“. Alte Striche sehen unverändert aus.
- Listen in Textboxen und Notizen: „- “ oder „* “ am Zeilenanfang wird zum Aufzählungspunkt, „1. “ startet eine Nummerierung (zählt automatisch). Enter setzt die Liste fort, Enter auf einem leeren Punkt beendet sie bzw. rückt aus. Tab/⇧Tab rücken ein und aus (bis 3 Ebenen, • ◦ ▪), umbrochene Zeilen stehen unter dem Text. Knöpfe in der Leiste für Aufzählung, Nummerierung, Ein- und Ausrücken – auch während des Schreibens. Auch im Export.
- Boards umbenennen: Ein Tipp auf den aktuellen Namen oben links reicht (vorher Doppeltipp, den Safari am iPad oft nicht erkennt) – auch für die oberste Ebene „Mappe“. Escape bricht ab.

## 1.0.8 Beta – 24. November 2026

- Grundfarbe Petrol statt Gelb (aktive Knöpfe, Werkzeugrad, Lineal- und Lehrengriffe, Verbindungsgriffe, Auswahl). Im Papier-Design etwas dunkler für besseren Kontrast. Die Stiftfarbe „Bernstein“ bleibt.
- Lizenz: GNU GPL v3 oder später (`LICENSE`). Repository öffentlich nutzbar, Installation ohne Deploy Key.
- README: Einrichtung hinter einem vorhandenen Nginx Proxy Manager.

## 1.0.7 Beta – 24. November 2026

- Auswahlrahmen: dünne, kräftig graue Linie (bei jedem Zoom 1 Bildpunkt, auch bei 5000 %) mit Fasspunkten an allen vier Ecken; jede Ecke ändert die Größe (die gegenüberliegende bleibt stehen).
- Drehen: Doppelt auf eine Ecke tippen (bei Skizzen auch doppelt auf den Strich) oder „↻ Drehen“ in der Leiste schaltet die Ecken zwischen Größe und Drehen um. Einrasten bei 15°-Schritten (Umschalttaste: immer), Winkelanzeige beim Drehen, „0°“ setzt zurück. Gilt für Skizzen, Texte, Notizen, Formen, Bilder und PDFs; Angeheftetes dreht mit, Verbindungen und Führungslinien folgen. Auch im Export.
- Rückgängig/Wiederherstellen bleibt erhalten: nach dem Neuladen und auf anderen Geräten (Claude-Version und eigener Server; im Browser-Modus nur in diesem Browser). Bis zu 120 Schritte je Board, gespeichert als Unterschiede in einem eigenen Eintrag „<Board>__verlauf“, damit das Board selbst nicht größer wird. In der Claude-Version werden bei sehr großen Änderungen die ältesten Schritte weggelassen (Grenze rund 240 KB).
- Mehrfachauswahl: gemeinsamer gestrichelter Rahmen mit vier Eckpunkten; die Auswahl lässt sich als Ganzes skalieren (Seitenverhältnis bleibt, Schriftgrößen wachsen mit) und um ihre Mitte drehen. Umschalten wie beim einzelnen Objekt: Ecke doppelt tippen oder „↻ Drehen“.

## 1.0.6 Beta – 23. November 2026

- Textboxen: Schriftgröße wie in einer Textverarbeitung – Zahlenfeld zum Eintippen (mit Liste üblicher Größen, Pfeiltasten), A− / A+ springen zur nächsten Größe; dazu ein eigener Fett-Schalter. Bisherige Boxen behalten ihr Aussehen.
- Werkzeugrad: Beschriftungen „Größe“, „Glättung“, „Deckkraft“ kleiner und in normaler Schreibweise statt Großbuchstaben.
- Farbfächer: keine Trennlinien mehr zwischen den Farbkacheln.
- Führungslinien: Linienende wählbar – Punkt am Objekt, Pfeil am Objekt, Pfeil am Text oder Pfeile an beiden Enden (auch im Export).
- Textboxen: Ausrichtung linksbündig, zentriert, rechtsbündig oder Blocksatz (auch im Export; die letzte Zeile eines Absatzes bleibt im Blocksatz linksbündig).
- Zoom bis 5000 % (bisher 500 %).
- Das Raster teilt sich beim Hineinzoomen weiter auf, statt riesige Kästchen zu zeigen.
- Pinselgröße ab 0,05 (bisher 0,5), damit man auch stark vergrößert fein zeichnen kann.
- Strichpunkte werden passend zur Zoomstufe genau gespeichert; Ellipsen und Kreise bekommen genug Stützpunkte.
- Der Fangbereich zum Antippen von Strichen, Verbindungen und Führungslinien bleibt bei jedem Zoom gleich groß auf dem Bildschirm (vorher wurde er beim Hineinzoomen riesig).
- PDFs: Bei starkem Zoom wird der sichtbare Ausschnitt zusätzlich in voller Auflösung gerendert, die Seite bleibt scharf.
- Lineal zeigt auch sehr feine Teilungen mit Nachkommastellen.
- Bei starkem Zoom bewegen sich Lineal, Bogenlehre, Objekte, Auswahlrahmen und Fluchtpunkte flüssig. Vorher sprangen sie in Safari (iPad) in großen Schritten, weil die Position auf ganze Zeichnungspixel gerundet wurde; sie wird jetzt per Transform gesetzt.
- Fasspunkte von Lineal und Bogenlehre lassen sich bei jeder Zoomstufe sicher greifen: Jeder hat eine unsichtbare Greiffläche von 44 Bildpunkten direkt auf dem Bildschirm (vorher wurden sie bei starkem Zoom im Browser manchmal nicht mehr getroffen).
- Zahlen auf Lineal, Bogenlehre, Zoom- und Maßstabsanzeige, Werkzeugrad und Maßangaben in IBM Plex Sans mit gleich breiten Ziffern statt Plex Mono: Die 0 hat keinen Punkt mehr und ist auch klein nicht mit der 8 zu verwechseln.

## 1.0.5 Beta – 20. November 2026

- Führungslinien für Textboxen: Textbox auswählen, den Griff links daneben auf ein Objekt oder eine Stelle ziehen. Die Linie beginnt am Text mit einem kurzen waagrechten Ansatz und endet mit Punkt oder Pfeil (umschaltbar in der Leiste). Endet sie auf einem Objekt, wandert sie mit, wenn es verschoben oder vergrößert wird. Mehrere Linien pro Textbox; ein Ende zurück auf die Textbox ziehen entfernt die Linie. Auch im Export.
- Dunkelmodus: Alle Farben werden hell dargestellt, auch die aus dem Farbfächer (Helligkeit umgekehrt, Farbton bleibt): Schwarz auf Papier ist im Dunkelmodus hell. Gespeichert wird immer die Papierfarbe.
- Export (PNG, JPG, PDF) sieht immer aus wie auf Papier, auch wenn er im Dunkelmodus erstellt wird. Hintergrund standardmäßig reinweiß wie eine Druckseite; wahlweise Papierton oder (PNG) transparent.
- Skizzen und Notizen auf PDF-Seiten und Bildern behalten im Dunkelmodus ihre Papierfarben, weil die Seite darunter hell bleibt.
- Textboxen: Der Cursor ist beim Bearbeiten gut sichtbar (kräftiges Blau statt Akzentfarbe), auch in Safari und Firefox, und steht gleich am Textende.
- Kopien herausziehen: Mit gedrückter Strg-Taste (Mac: ⌘ oder ⌥) ein Objekt oder eine Auswahl ziehen erzeugt eine Kopie, das Original bleibt liegen. An Bildern und PDF-Seiten angeheftete Skizzen und Verbindungen innerhalb der Auswahl kommen mit. Ein Klick ohne Ziehen erzeugt keine Kopie; Rückgängig entfernt die Kopie in einem Schritt.

## 1.0.4 Beta – 18. November 2026

- Lineal wie in Concepts: endlos, es geht bei jeder Zoomstufe durch den ganzen Bildschirm. Die Drehpunkte haben einen festen Abstand zum Verschiebepunkt und sind so immer bedienbar. Die Teilung wird je nach Zoom feiner oder gröber; die Zahlen zählen vom Verschiebepunkt aus.
- Drehen läuft gleichmäßiger: kein Sprung mehr beim Greifen eines Drehpunkts, sanfteres Einrasten bei 15°-Schritten (Umschalttaste rastet immer ein), die Gradanzeige zeigt Zehntelgrad.
- Bogenlehre: bleibt beim Hinein- und Herauszoomen gleich groß auf dem Bildschirm, wie das Lineal. Das angezeigte Maß passt sich dem Zoom an.
- Striche an Bogenlehre, Lineal und Formen liegen exakt auf ihrer Bahn: keine Nachlauf-Glättung mehr bei geführten Strichen, Bögen mit Stützpunkten alle 1,5 Bildpunkte, beim Hineinzoomen werden Strichpunkte feiner gespeichert.
- Handballen verschiebt Bogenlehre und Lineal nicht mehr: Ein Finger auf dem Ring der Lehre oder auf dem Lineal wird in den 2 Sekunden nach dem Stift ignoriert, und mit dem Finger verschoben wird erst ab einer deutlichen Bewegung (12 Bildpunkte). Verschiebe- und Drehpunkte reagieren wie bisher sofort.
- Liegt der Verschiebepunkt außerhalb des Bildes oder unter Werkzeugrad, Werkzeugleiste oder Kopfzeile, rückt er in den freien Bereich.
- Die Teilungsstriche von Lineal und Bogenlehre sowie die Linien des Perspektivrasters bleiben bei jeder Zoomstufe gleich fein. Bisher wurden sie in Safari und Chrome beim Hineinzoomen dicker.

## 1.0.3 Beta – 18. November 2026

- Aquarell wirkt jetzt wässrig: ausgefranste Ränder, Papierkörnung, ungleichmäßig verteiltes Pigment und ein leicht dunklerer Trocknungsrand nur außen. Zum Strichende hin reißt die Farbe wie bei einem trockenen Pinsel in Borstenspuren auf. Wo der Pinsel über sich selbst geht, entstehen keine Spuren quer durch die Fläche.
- Aquarell-Striche haben stumpfe statt spitzer Enden.
- Der Export zeigt Aquarell genauso wie die Fläche.

## 1.0.2 Beta – 18. November 2026

- Aquarell: keine Linien mehr in der Farbfläche, wenn der Pinsel über sich selbst geht. Die Kontur fällt weg, der Strich besteht nur noch aus versetzten, transparenten Farbschichten. Bestehende Aquarell-Striche werden automatisch neu dargestellt.

## 1.0.1 Beta – 17. November 2026

**Keine Verbindungen zu fremden Servern mehr**
- Schrift IBM Plex in die App eingebettet statt von Google Fonts geladen
- Strichglättung in die App eingebettet statt von jsDelivr geladen
- PDF-Anzeige (pdf.js) und PDF-Export (jsPDF) liegen in `public/vendor/` statt bei cdnjs
- Der Server erlaubt dem Browser nur noch Inhalte vom eigenen Server (Content Security Policy)
- Lizenzen der mitgelieferten Teile in `public/vendor/LICENSES.md`

## 1.0.0 Beta – 17. November 2026

Erste Version im Repository, als Beta zum Ausprobieren im Alltag.

**Fläche und Inhalte**
- Unendliche Fläche mit Zoomen und Verschieben (Finger, Trackpad, Maus), Boards in Boards
- Text, Notizkarten, Formen (Rechteck, Ellipse, Raute), Pfeile gerade oder gewinkelt
- Bilder und PDFs per Einfügen, Drag & Drop oder Datei-Auswahl
- PDFs: blättern über eine feste Leiste. Skizzen, Texte und Notizen hängen an der jeweiligen Seite, Seiten lassen sich samt Notizen als Bilder auslegen
- Erscheinungsbild Dunkel oder Papier

**Zeichnen**
- Werkzeugrad mit fünf frei belegbaren Plätzen und Radierer
- 13 Stiftarten: Feinliner, Stift, Bleistift, Marker, Pinsel, Aquarell, Breitfeder, Kreide, Spray, Schraffur, Kreuzschraffur, Strichlinie, Strich-Punkt
- Größe, Glättung, Deckkraft je Stiftart. Drehbarer Farbfächer mit 358 Farben, HSL, Hex, zuletzt verwendete Farben
- Radierer wie ein echter Radiergummi (kürzt und trennt Striche)
- Apple Pencil zeichnet immer, der Finger wählt aus und verschiebt

**Zeichenhilfen und Maße**
- Linie, Rechteck, Ellipse mit Maß- und Winkelanzeige, Halten am Strichende macht gerade
- Lineal, Bogen- und Ellipsenlehre, Perspektiv-Raster (1-, 2-, 3-Punkt, Isometrie, Dimetrie, Kavalier) mit Einrasten
- Maßstab und Einheiten pro Board (px, mm, cm, m), Raster mit Einrasten

**Export und Betrieb**
- Export als PNG, JPG oder PDF: ganzes Board, Auswahl oder aufgezogener Bereich
- Eigener Server mit Passwort-Anmeldung, Live-Abgleich zwischen Geräten, Docker- und systemd-Betrieb, Update-Skript
