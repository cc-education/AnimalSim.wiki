# Koordination eines fächerverbindenden, jahrgangsstufenübergreifenden Projektes
An dem Projekt sind insgesamt drei sogenannte "Differenzierungs-Kurse" der Jahrgangsstufen 8 und 9 beteiligt. Der Schaffensprozess vollzog sich in drei wesentlichen aufeinander aufbauenden Stufen wie folgende Grafik illustriert: 
![](https://github.com/cc-education/AnimalSim/blob/master/Arbeitsschritte.png) 

## verbindende Unterrichtsziele
* Förderung der Umweltbildung
* Sensibilisierung für die Auswirkung von veränderten Umweltbedingung auf Lebewesen unserer Lebenswelt
* Erweiterung fächerübergreifender Denk- und Sichtweisen
* Jahrgangsstufenübergreifende Kollaborationen
* Umgang mit digitalen Medien und Werkzeugen 

## Austausch und Kollaboration durch den Einsatz digitaler Medien
Die eigens für dieses Projekt programmierte Webseite mit eingebetteten Blog bildete eine schülerorientierte, leicht zu bedienende Plattform zum gemeinsamen kollaborativen Arbeiten über Fächer und Jahrgangsstufen hinweg.

Webseite und Blog wurden mit Hilfe des cloudbasierten CMS wix.com erstellt und administriert. Alle Schüler\*innen hatten ihren eigenen Zugang und Rechte als Blog-Autor\*in.
Die Webseite, in die der Blog-Teil eingebettet ist, wurde von uns Lehrkräften in Hinblick auf Inhalte und Struktur entwickelt.

## Förderung von Medienkompetenzen im Sinne des Medienkompetenzrahmens NRW
Alle Unterrichtsreihen eignet sich insbesondere durch die Blog-Funktion der Projekt-Webseite neben der Vermittlung relevanter informatorischer und biologischer Inhalte gezielt für die Medienkompetenzförderung im Sinne des [Medienkompetenzrahmens NRW](https://medienkompetenzrahmen.nrw/medienkompetenzrahmen-nrw/): Alle sechs [Kompetenzbereiche](https://medienkompetenzrahmen.nrw/fileadmin/pdf/LVR_ZMB_MKR_Rahmen_A4_2019_06_Final.pdf) werden in hohem Maße Bereichen gestärkt. 

In der den Übersichtsrastern der jeweiligen Makro-Planung sind die geförderten Medienkompetenzen aufgeführt.

# NW-Kurs
# Diff-IT (8)
**Die Simulation der Sensorik einer Wespe wurde von dem Differenzierungskurs Informatik der Jahrgangsstufe 8 modelliert und mit Hilfe der SenseBox - einer Arduino-kompatiblen MCU - sowie zugehöriger, speziell für die Messung von Umweltdaten entwickelten Sensoren implementiert.**

**Die insgesamt 20 Schüler\*innen verfügten über Programmierkenntnisse auf Einsteiger\*innen-Niveau.**
**Ihre Arbeitsschritte und Ergebnisse haben sie schriftlich in Form von Blog-Artikeln zusammengefasst, durch Screenshots und Bilder illustriert und kritisch reflektiert. Darüber hinaus können die (Teil-) Ergebnisse der Schüler\*innen für die Wiederverwendung aus dem Blog herunter geladen werden.**

## Ziele der Unterrichtsreihe
Die Ziele der Unterrichtsreihe decken sich mit denen auf den [Seiten der SenseBox](https://sensebox.de/docs/lehrkraefte_senseBox_de.pdf) definierten grundlegenden Ziele des Microcontrollers und werden hier zitiert und ergänzt:

* Erlernen der Grundlagen der Programmierung (über den Informatikunterricht hinaus)
* Eigenständige Erfassung und Auswertung von Umweltdaten

## Didaktische Konzeption
Die 20 Schüler\*innen hatten zum Zeitpunkt der Durchführung erstmalig in ihrer Schulkariere seit fünf Monaten Informatik-Unterricht. Ihre Programmierkenntnisse sind deswegen als basal einzustufen. Mit Hilfe der Programmierumgebung Sonic Pi ("\Audible Programming\") hatten sie bereits den Einsatz von Kontrollstrukturen erlernt und eingesetzt. Die Verwendung von Variablen sowie die  Ausgabe von Strings haben sie im Rahmen des Projekts neu erlernt.
Aus diesem Grunde war für die Wahl des Systems relevant, dass sich die MCU über eine block-basierte Programmierung ansteuern ließ, um den Schüler\*innen die Programmierung zu erleichtern.
Die Arduino-Blockly hat sich für unsere Zwecke äußerst bewährt: Die Oberfläche lässt sich leicht bedienen, ist sehr gut dokumentiert und die Ansteuerung der Sensoren funktioniert fehlerfrei. Die Schüler\*innen kamen sehr schnell zu Ergebnissen und haben nach eigenen Angaben Spaß an der Programmierung gehabt.

Wie jede Lerngruppe ist diese sehr heterogen und die Interessensschwerpunkte verschieden. Deswegen wurde eine umfangreiche Materialsammlung (Lernkarten, Erklärvideos, Musterlösungen) online bereit gestellt. Dies hat die Schüler\*innen darüber hinaus in der selbstgesteuerten und eigenverantwortlichen Gruppenarbeiten unterstützt.

Vielen Schüler\*innen ist die schriftliche Dokumentation und adressatengerechte Präsentation der eigenen Arbeitsschritte schwer gefallen. Das Verfassen von Blog-Artikeln hat allerdings eine hohe Motivation dargestellt. Methoden der Deutsch-Didaktik ("Schreib-Werkstatt") empfehlen sich hier.

Alle von den Schüler\*innen dieses Kurses verfassten Artikel wurden im Blog mit dem Label "Simulation der Sensorik" versehen.

## Digitale Werkzeuge
### SenseBox
Für die Realisierung der Simulation einer Wespe mittels eines Microcontrollers haben wir uns für die SenseBox entschieden.
> Die senseBox:edu ist ein Elektronikbausatz für Schulen, Universitäten und Bildungseinrichtungen, bei dem das Experimentieren und Programmieren unter Einsatz von Sensoren im Vordergrund steht. Neben einer programmierbaren Open-Source Mikrocontrollereinheit (MCU), die Arduino kompatibel ist, sind Sensoren, Bauteile zur Übertragung von Daten ins Internet und weiteres Zubehör im Lieferumfang enthalten. Mit der senseBox:edu können Grundlagen der Informatik an realen Problemstellungen aus dem gesamten MINT-Bereich erlernt sowie eigene Messgeräte für verschiedene Zwecke mit wenig Aufwand gebaut und programmiert werden. Sensoren für die Messung von verschiedenen Umweltphänomenen wie Temperatur, Luftfeuchtigkeit, Luftdruck, Beleuchtungsstärke, UV-Strahlung, Lautstärke, Distanzen (per Ultraschallsensor) sowie Neigung und Ausrichtung ermöglichen ein kreatives Arbeiten an einer Vielzahl von Fragestellungen.
 
Insgesamt wurden folgende Hardware-Komponenten angeschafft und verwendet:
* Fünf SenseBox-MCUs für das Programmieren in Teams (4 Schüler*innen pro Gruppe)
* Fünf OLED-Displays
* Luftdruck-Sensor
* Bodenfeuchtigkeitssensor
* Temperatur- und Luftfeuchtigkeitssensor
* Feinstaubsensor 
* UV-/ Helligkeitssensor
* RGB-LEDs
* Breadboards
* Jumper Kabel

## Struktur der Unterrichtsreihe

In der folgenden Übersicht finden Sie die Makroplanung der Reihe mit allen verwendeten Arbeitsmaterialien und Produkten der Schüler\*innen.
Der besseren Lesbarkeit halber können Sie sich das [Reihen-Übersichtsraster](https://github.com/cc-education/AnimalSim/blob/master/Reihenplanung%20Diff-8%20IF.pdf) als PDF herunterladen.

Als Kooperationspartner für diese Reihe stand das Schüler\*innen-Labor der Rheinischen FH unter der Leitung von Prof. Doost zur Verfügung, dem wir für die hilfreiche Unterstützung zusammen mit seinem Team danken.

Einheit        | Dauer und Arbeitsform         | Thema  | Material/ Aufgabenstellung  | Produkt  | Kompetenzen: [(M)edienkomptetenzen](https://medienkompetenzrahmen.nrw/fileadmin/pdf/LVR_ZMB_MKR_Rahmen_A4_2019_06_Final.pdf), [(I)nformatik-Lehrplan](https://www.schulentwicklung.nrw.de/lehrplaene/lehrplannavigator-s-ii/gymnasiale-oberstufe/informatik/informatik-klp/kompetenzen/kompetenzen.html)  |
| ------------- |:-------------:| -----:| -----:|-----:|-----:|
| 1      | 1 Doppelstunde, Plenum und Gruppenarbeit | Die Sensorik der Wespe | [Blog-Artikel des NW-Kurses der Jahrgangsstufe 9](https://jacanthes.wixsite.com/tiersimulationen/blog/categories/biologie) zu den relevanten biologischen Daten einer Wespe und Zuordnung zu den SenseBox-Sensoren |  [Blog-Artikel "Sensorenplan"](https://jacanthes.wixsite.com/tiersimulationen/post/die-sensoren-der-wespe-und-wie-sie-sich-programmieren-lassen)| **M**: 1.1, 1.2, 1.3, 2.1, 2.2, 3.1, 4.1, 4.3, 6.1<br>**I**: Argumentieren, Kommunizieren und Kooperieren, Informatik-Systeme, Informatik, Mensch und Gesellschaft |
| 2      | 1 Doppelstunde, Gruppenarbeit | Modellierung einer \"Stress-Ampel\" für die jeweiligen Sensoren, Informationen über Sensoren der SenseBox recherchieren und auswerten | [Arbeitsblatt Stress-Ampel](https://github.com/cc-education/AnimalSim/blob/master/AB%20Stressampel.odt) |  Antizipierte Schwellenwerte für den jeweiligen Sensor | **M**: 6.1, 6.3<br>**I**: Argumentieren, Kommunizieren und Kooperieren, Informatik-Systeme, Informatik, Mensch und Gesellschaft |
| 3      | 1 Doppelstunde, Gruppenarbeit | Arbeiten mit der SenseBox I: Selbstgesteuertes Erlernen der Programmierung mit Arduino-Blockly, Auseinandersetzung mit der Hardware, Blog-Artikel verfassen| [Arbeitsblatt zu SenseBox und Hardware](https://github.com/cc-education/AnimalSim/blob/master/AB%20interne%20LEDs_SenseBox.odt) |  Dokumentation von Arbeitsschritten und Problemen im Blog | **M**: 1.1 - 1.3, 2.1, 2.2, 3.1, 4.1, 6.1 -6.3<br>**I**: Implementieren, Kommunizieren und Kooperieren, Informatik-Systeme, Daten und ihre Strukturierung, Algorithmen |
| 4      | 1 Doppelstunde, Gruppenarbeit | Arbeiten mit der SenseBox II: Arbeiten mit Variablen und einem externen Display, Blog-Artikel verfassen| [Arbeitsblatt zu Display und Variablen](https://github.com/cc-education/AnimalSim/blob/master/AB%20Display_Variablen.odt) |  Dokumentation von Arbeitsschritten und Problemen im Blog | **M**: 1.1 - 1.3, 2.1, 2.2, 3.1, 4.1, 6.1 -6.3<br>**I**: Implementieren, Kommunizieren und Kooperieren, Informatik-Systeme, Daten und ihre Strukturierung, Algorithmen|
| 5      | 5 Doppelstunden, Exkursion zum [zdi-Schüler*innen-Labor der Rheinischen FH](https://rfh-koeln.de/die_rfh/servicebereiche/schuelerlabor/index_ger.html), Gruppenarbeit | Implementierung der Stress-Ampel für alle verwendeten Sensoren, Blog-Artikel verfassen|  |  5 Blog-Artikel zur [Simulation der Sensorik](https://jacanthes.wixsite.com/tiersimulationen/blog/categories/sensorik)  | **M**: 1.1 - 1.3, 2.1, 2.2, 3.1, 4.1, 6.1 -6.3<br>**I**: Implementieren, Kommunizieren und Kooperieren, Informatik-Systeme, Daten und ihre Strukturierung, Algorithmen|
| 6      | 1 Doppelstunde, Plenum, Gruppenarbeit | Schreibwerkstatt (Blog-Artikel überarbeiten, Fotos ergänzen, Veröffentlichungslizenzen und Quellenangaben), Diskussion der Ergebnisse |  |   | **M**: 4.1 - 4.3<br>**I**: Kommunizieren und Kooperieren, Darstellen, Argumentieren|
| 7     | 1 Doppelstunde, Plenum, Gruppenarbeit | Zusammenfügung aller Teilergebnisse (insgesamt 5 Stress-Ampeln für 5 Sensoren) zu einem Gesamtergebnis |  |Blog-Artikel (fehlt)   | **M**: 6.2-6.4<br>**I**: Implementieren|
| 8     | 1 Stunde, Plenum, Gruppenarbeit | Übergabe der fertigen Sensorik an den Diff-Kurs IT der Jahrgangsstufe 9 (3D-Druck) |  |   | **M**: 3.1, 4.1<br>**I**: Kommunizieren und Kooperieren|
| 9     | 1 Doppelstunde, kursübergreifende Gruppenarbeit | Erarbeitung einer gemeinsamen Bühnenpräsentation zur Vorstellung des Exponats |  |[Folien Bühnenpräsentation](https://github.com/cc-education/AnimalSim/blob/master/KAS_Präsentation_AnimalSim.pdf)   | **M**: 3.1, 4.1<br>**I**: Kommunizieren und Kooperieren|
|10|Gemeinsame Kursübergreifende Abschlussveranstaltung mit Bühnenpräsentation |

# Diff-IT (9)

Der grobe Reihenverlauf des Differenzierungskurses der Jahrgangsstufe 9 war geprägt von einem extrem knappen Zeitplan. Da der Kurs von mir erst zum neuen Jahr übernommen werden konnte, waren insgesamt nur fünf Doppelstunden eingeplant - dank dem Sturmtief Sabine, durch das am stürmischen Montag alle Kölner Schulen geschlosse werden mussten, waren es im Endeffekt sogar nur vier Doppelstunden. Aus schulorganisatorischen Gründen konnte sogar - leider nur für einen Teil der Schüler\*innen - ein vier Stunden Block an einem Tag gesetzt werden, so dass der Ausfall durch Sabine kompensiert werden konnte.

Die gesamte Reihe lässt sich in drei Blöcke gliedern: Einführung, Arbeit an der Robo-Wespe und Zussammenbau & Bloggen. 

Block 1: Einführung - Zeit: 2 Unterrichtsstunden
Die Einführung in TinkerCAD wurde bewusst spielerisch gehalten, um den intuitiven Zugang, den dieses Browserbasierte Tool ermöglicht (siehe auch Kapitel Mikroplanung/3D-Modellierung & 3D-Druck), voll auszuschöpfen. So wurde als einzige Aufgabe gestellt, das Tool ausgiebig zu testen. Als einzige Vorrausetzung wurde gegeben, ein erste 3D-Modell, das die Schüler\*innen selbst wählen konnten, zu kreieren. 

Block 2: Arbeit an der Robo-Wespe - Zeit: 6 Unterrichtsstunden
Die selbsterstellten ersten 3D-Modelle der Schüler\*innen wurden zur nächsten Unterrichtssitzung am heimischen 3D-Drucker ausgedruckt. Dieses Vorgehen hatte mindestens zwei Gründe: Erstens bietet ein solches erstes, kleines und durch die Schüler\*innen selbst modelliertes 3D-Objekt eine enorme intrinsische Motivation. Zweitens kann an den Schüler\*innenmodellen gut die Diskrepanz zwischen am Computer entwickeltem 3D-Modell und fertig, gedrucktem und realen 3D-Objekt aufgezeigt werden. So stellten sich heraus, das sowohl sehr filigrane als auch frei schwebende Teile eines 3D-Modells nur schwer oder gar nicht mit einem 3D-Drucker gefertigt werden konnten. 

Auf dieser Grundlage konnte dann die Arbeit an dem eigentlichen 3D-Modell einer Wespe aufgenommen werden. Diese wurde dabei bewusst mit einem hohen kooperativen Moment versehen, um die fünf Elemente kooperativen Lernens wie so Green (2004) vorstellt - positive Abhängigkeit, untersützende Interaktion, individuelle Gruppenverantwortlichkeit, gruppeninterne Kommunikation und kontinuierliche Gruppenbewertung (Vgl. Green, Norm (2004): Der Unterschied zwischen Kooperativem Lernen und Gruppenarbeit besteht in den 5 grundlegenden Elementen. Originaltitel: The Difference between Cooperative Learning and Group Work are the 5 Basic Elements. Übersetzt von Carmen Druyen. Einzusehen auf http://methodenpool.uni-koeln.de/koopunterricht/ger_the_difference.pdf (18.02.2020)) - zur Unterstützung der Erreichung des knapp terminierten Ziels in die Gruppenarbeit einzubringen. Dazu wurden die Gruppen am Anfang der Arbeitsweise vor die Aufgabe gestellt, insgesamt vier Rollen an die vier Gruppenmitglieder eigenständig zu verteilen: Gruppenleiter\*in, 3D-Modellier\*in, Blogger\*in und Spion\*in. Die Rollen 3D-Modellier\*in und Blogger\*in tragen insgesamt die inhaltliche Veranwortung - erstere ist zuständig für die Entwicklung des 3D-Modells, zweiteres für die Dokumentation desselben. Die oder der Spion\*in wiederum darf sich Anregungen in anderen Gruppen suchen. Die Person, die die Rolle Gruppenleiter\*in inne hat, trägt letztenendlich die gesamte Verantwortung für das Projekt und kann Arbeit auch dilligieren. Wichtig jedoch und für die Schüler\*innen stets transparent zu betonen ist, dass diese Rolle nur Verantwortung aber keine festen Arbeitsbereiche definieren. Alle Gruppenmitglieder sollten die zwei Hauptaufgaben dieser Gruppenarbeit tragen: 3D-Modellierung und die Dokumentation derselben. 

Interessant war, dass eine Kooperation aber nicht nur durch die Struktur der Lehrkraft, sondern auch durch gruppeninterne Dynamik eingebracht wurde. So war es "natürliche" Entwicklung innerhalb der Gruppen, dass innerhalb der 3D-Modellierung das Modell auch inhaltlich aufgeteilt wurde. Eine Person machte den Kopf der Wespe, eine andere den Körper und wiederum eine andere Person die Beine, Fühler und Flügel. Neben der daraus zwigend resultierenden Kooperation, reflektierten die Schüler\*innen während der Dokumentation innerhalb des Blogs nicht nur eine enorme inhaltliche Entlastung, sondern zugleich das Potenzial, das 3D-Modell der Wespe detailierter zu entwickeln. 

* Bei Schwierigkeiten -> Aufgabe des Spions sich Tipps bei anderen Gruppen zu erhalten, Lehrkraft nur allerletzter Ansprechpartner 



Block 3: Zusammenbau & Bloggen - Zeit: 4 Unterrichtsstunden
* ZUsammebau größtenteils durch Planung der Schüler\*innen


# Kooperationspartner

## schulinterne Kooperation

Neben der projektinternen Vernetzung von Frau Andrea Heiseler, Jaqueline Anthes und Florian Haase, gab es noch schulinterne Kooperationen mit Kolleg\*innen, die nicht direkt am Projekt beteiligt waren. Dazu gehören insbesondere die Kunstfachlehrerinnen Marleen Götza und Dr. Anke Heyen. Marleen Götza zeichnete dabei die auf unserem Blog publizierte Zeichnung einer "Robo-Wespe", die sinnbildlich für unser gesamtes Projekt steht. Die Schattierung und grobe, farbliche Gestaltung der Flächen wiederum, wurden von Dr. Anke Heyen vorgenommen.


## schulexterne Kooperation

Rheinische Fachhochschule 

Stadtbibliothek Köln

# Didaktischer Kommentar 

MKR NRW???