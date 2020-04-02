# Simulation von Verhaltensmustern von Wespen mittels Sensoren und Aktoren

Für die Realisierung der Simulation einer Wespe mittels eines Microcontrollers haben wir uns für die SenseBox entschieden. 
Die SenseBox wurde von einem Forschungsteam am [Institut für Geoinformatik](https://www.uni-muenster.de/Geoinformatics/en/) der Uni Münster zur "Datenerhebung mit selbstgebauten Sensorstationen" entwickelt. Basierend auf Arduino Mikrokontrollern, Sensoren und Zubehör ist ein sogenanntes _Citizen Science Toolkit_ entstanden.
Auf der Hersteller wird das Toolkit folgendermaßen zusammengefasst:
> Die senseBox:edu ist ein Elektronikbausatz für Schulen, Universitäten und Bildungseinrichtungen, bei dem das Experimentieren und Programmieren unter Einsatz von Sensoren im Vordergrund steht. Neben einer programmierbaren Open-Source Mikrocontrollereinheit (MCU), die Arduino kompatibel ist, sind Sensoren, Bauteile zur Übertragung von Daten ins Internet und weiteres Zubehör im Lieferumfang enthalten. Mit der senseBox:edu können Grundlagen der Informatik an realen Problemstellungen aus dem gesamten MINT-Bereich erlernt sowie eigene Messgeräte für verschiedene Zwecke mit wenig Aufwand gebaut und programmiert werden. Sensoren für die Messung von verschiedenen Umweltphänomenen wie Temperatur, Luftfeuchtigkeit, Luftdruck, Beleuchtungsstärke, UV-Strahlung, Lautstärke, Distanzen (per Ultraschallsensor) sowie Neigung und Ausrichtung ermöglichen ein kreatives Arbeiten an einer Vielzahl von Fragestellungen.

Erstes zentrales Argument für die Anschaffung des Systems sind die sechs analogen I/Os und die damit einhergehende Messgenauigkeit, die für die Simulation der natürlichen Sensoren einer Wespe nötig sind.
 
Insgesamt wurden folgende Hardware-Komponenten für die Gruppenarbeit in fünf Teams (4 Schüler*innen pro Gruppe)angeschafft und verwendet:
* Fünf SenseBox-MCUs
* Fünf OLED-Displays
* Luftdruck-Sensor
* Bodenfeuchtigkeitssensor
* Temperatur- und Luftfeuchtigkeitssensor
* Feinstaubsensor
* UV-/ Helligkeitssensor
* RGB-LEDs
* Breadboards
* Jumper Kabel

Das zweite wichtige Argument für die Verwendung der SenseBox ist die nahezu intuitiv bedienbare _Arduino Blockly_-[Programmieroberfläche](https://blockly.sensebox.de/), die stabil und zuverlässig in allen Browsern als Web-App läuft.
Selbst Schüler*innen ohne Vorkenntnisse können so problemlos in die Programmierung von Sensoren sowie einiger Aktoren (LEDs, Display, Audio und Stepper- bzw. Servo-Motor) einsteigen. Ein deutschsprachiges Tutorial in Form eines GitBooks begleitet die Schüler*innen sogar im eigenständigen Arbeiten. Der Quellcode wird gut sichtbar im rechten Fensterbereich angezeigt, sodass der Quellcode bereits während der Programmierung mit Blöcken in den Unterricht einbezogen werden kann.
Die so programmierten "Sketche" können online kompiliert und leicht und unkompliziert per USB auf die SenseBox als .ino-Dateien übertragen werden. Auch das Speichern von Blöcken im XML-Format ist möglich.
![](https://github.com/cc-education/AnimalSim/blob/master/Blockly%20Programmieroberfläche.jpg)


# 3D-Modellierung & 3D-Druck 

Die 3D-Modellierung und der 3D-Druck bilden nicht nur in moderner Fertigungstechnik, technischer Entwicklung und wissenschaftlicher Forschung eine zunehmend prominentere Rolle, sondern hält auch Einzug in die moderne Didaktik schulischen Unterrichts. Von vielen noch oft stiefmütterlich als technische "Spielerei" abgetan, bietet die Modellierung von 3D-Objekten und der spätere Druck eine enorme Bandbreite an für die Schüler\*innen interessanten fächerübergreifenden Entwicklungsmöglichkeiten. So sind die Schüler\*innen vor komplexen visuellen und technischen Probleme gestellt, die sie - bei passendem Setting - selbstgesteuert und selbstbestimmt lösen können. Ist der Druck - wie in unserem Fall - zudem fächer- und stufenübergreifend mit anderen Teilbereichen des naturwissenschaftlich-technischen Zweigs verknüpft, können sich die Schüler\*innen zudem in kooperativer Teamarbeit ausprobieren. Die komplette Bandbreite von komplexen Problemlösungsstrategien bis hin zu anspruchsvoller kommunikativer Arbeit ist folglich vertreten.   

Das Funktionsprinzip eines, bzw. unseres verwendeten 3D-Druckers ist simpel: ein beheizbarer Druckkopf verflüssigt einen dünnen 1,75 mm dicken Kunststofffaden (in unserem Fall ist dieser Kunststoff vollkommen kompostierbares PLA). Durch Bewegeung des Druckkopfes kann schichtweise ein 3D-Modell "gedruckt" werden. Dieses Schmelzschitungsverfahren, zu englisch "Fused Deposition Modeling" (FDM), ist dabei mit einer computergesteuerten Heißklebepistole mit besonderem Material vergleichbar. 

## Warum in unserem Projekt 3D-Modellierung und 3D-Druck Verwendung fand 

Zusätzlich zur Sensorik soll das Modell noch die Form einer Wespe imitieren. Dafür gibt es mindestens drei Gründen, wovon zwei zweckmäßig und das dritte schülerorientiert sind : Erstens wirkt auf diese Weise das Modell realistischer. Allein die Form ruft bei vielen Menschen schon Assoziationen hervor, die als Arbeitsbasis und Wechselwirkungsgrundlage unserer Grundidee - eine erfahrbare und automatisierte Prävention eines Wespenstiches zu kreieren - dienen. Anders gesagt: um Menschen durch Wechselwirkung mit einem Modell zu verdeutlichen, wann Wespen zustechen und wann nicht, ist es zwingend erforderlich, dass sie auch eigene Erfahrung mit in die Simulation bringen, um diese zu überprüfen und zu ergänzen. 

Zweitens ermöglicht der 3D-Druck insbesondere eine zusätzliche materialisierte Möglichkeit, Stressreaktion zu veranschaulichen. So ist in unserem Fall der Körper der Wespe aus so genanntem Thermofilament - einem Material, dass bei Temperaturänderung seine Farbe ändert. Auf diese Weise kann die Reaktion der Wespe auf Temperaturveränderungen visuell verdeutlicht werden. 

Drittens bietet dieses Projekt den Schüler\*innen  eine hervorragende Möglichkeit, sich mit dem zukunftsorientiertem Themenbereich "3D-Modellierung und 3D-Druck"  auseinanderzusetzen. Hervorragend, da in diesem Fall dieser Themenbereich niemals losgelöst, sondern immer als vermitteltender Teil innerhalb eines den Alltag bereicherden Systems gedacht wird. Die Automatisierung des Stressverhaltens einer Wespe bietet also ein praxisnahes, sinnvolles und für die Schüler*innen nachvollziehbares Anwendungsbeispiel der 3D-Modellierung und dem sich anschließendem 3D-Druck. 

## TinkerCad - ein intuitives, schülerfreundliches und cloudbasiertes 3D-Modellierungsprogramm 

Auf der Suche nach einem für die Schüler\*innen geeigneten und leicht zugänglichen Tool, um 3D-Modelle selbst zu kreieren und zu entwickeln, gab es jede Menge zur Verfügung stehende Software. Von Sketch-Up, einem cloudbasierten Browser-3D-Modellierungs-Tool bis hin zu Open-Source Giganten wie Blender stach ein besonderes Konzept heraus: TinkerCAD. Für dieses Programm sprechen mindestens drei Gründe: 

Erstens ist TinkerCAD cloud- und browserbasiert. Auf diese Weise ist man als schulische Institution nicht darauf angewiesen, dass Fremdsoftware auf den meist fremd gehosteten Schulrechnern installiert wird. Außerdem können aso die Schüler\*innen - bei Interesse - auch von Zuhause über jedwedes internetfähiges Endgerät auf ihre Ergebnisse und die 3D-Modellierungssoftware zugreifen.     

Zweitens ist TinkerCAD perfekt für den schulischen Alltag konstruiert. Eine Anmeldung über E-Mail-Adresse und Passwort muss nur die Lehrkraft vornehmen. Die Schüler\*innen wiederum greifen über einen generierten Klassencode in Form einer mehrstelligen zufälligen Zahl und zuvor erstelle Nutzer mit Spitznamen auf TinkerCAD zu. Die Nutzer werden dabei von der Lehrkraft erstellt, wobei es selbstredend nicht notwendig ist, Klarnamen anzunehmen. Um die aktuellen Datenschutzbestimmungen einzuhalten reicht es dabei völlig, eigene Namen zu finden oder zu erstellen oder aber einfach die Anfangsbuchstaben des Vornamens zu nehmen. 

Letztens bietet TinkerCAD einen intuitiven, für die Schüler\*innen leicht zu begreifenden Zugang zur 3D-Modellierung. Der Aufbau eines 3D-Modelles erfolgt dabei durch einfache geometrische Objekte wie Quader, Pyramiden oder Zylinder. Jede geometrische Figur kann dabei zwei Zustände haben: sie kann "solide" sein oder als "Bohrung" fungieren. Als Beispiel: soll ein Quader mit einem kreiförmig-zylindrischen Loch in der Mitte konstruiert werden. Wird einfach ein Zylinder der passende Größe als Bohrung definiert und in einen als solide angegebenen Quader geschoben. Gruppiert man die Objekte zu einem Objekt, nimmt TinkerCad die Bohrung vor. 

![](https://raw.githubusercontent.com/cc-education/AnimalSim/master/screenshot_modell_wespe_tinkercad%20(2).png) Abbildung 1a ![](https://raw.githubusercontent.com/cc-education/AnimalSim/master/screenshot_modell_wespe_tinkercad%20(1).png) Abbildung 1b

finales Modell mit ungruppierten (a) und gruppierten (b) Elementen. Insbesondere in Bild (b) gut zu erkennen, sind die Quader, die als Bohrung definiert sind und bei Gruppierung aller Elemente die eingeschlossenen Objektteile ausschneiden (Bild (a)).

## Der 3D-Druck - Kooperation mit der Stadtbibliothek Köln 

Als größte Schwierigkeit und neben den sonstigen, organisatorischen Herausforderungen gestaltete sich der Druck des erstellten 3D-Modells. Hierbei lieferten Christine Kern und Bodo Pohla von unserem Kooperationspartner, der Stadtbibliothek Köln, nicht nur das benötigte Material, sondern investierten auch enorm viel Zeit und Sachverstand in den 3D-Druck unsere Exponats. Besonders bemerkenswert war dabei die vollkommen unkomplizierte Kommunikation, die für ein solch großes Projekt immer und überall nötig ist. So waren die Modelle dank der ständigen Arbeit von Frau Kern und Herrn Pohla innerhalb weniger Tage fertig (und das bei Druckzeiten von mehreren Stunden pro Modell). 

Zudem lieferten unsere Kooperationspartner auch fur unsere Zwecke hervorragend geeignetes Filament. So besteht der Körper der Wespe aus sogenanntem Thermofilament. Dieses Material ändert bei Wärmeveränderung die Farb - in unserem Fall ist es bei Normaltemperatur rot und wird bei Temperaturen über 30°C weiß. Die Flügel wiederum bestehen aus einem im dunkeln leuchtendes PLA; auf diese Weise konnte wir auch das Verhalten der Wepse in der Nacht simulieren - die im dunkeln leuchtenden Flügel symbolisieren dabei den Flug in ihr heimisches Nest.


## Von Erfolgserlebnissen und Schwierigkeiten - Verbau der Sensorik in unserem 3D-Modell

Die ursprünglich geplante Pränsetation des Exponats beinhaltete einen 3D gedruckten Sockel. In diesem sollte die gesamte Sensoriksteuerung untergebracht werden. Die Außenwände dieses Sockels sollte wiederum den Projektitel und die wichtigsten Kooperationspartner zeigen. Auf dieser "Box" wiederum sollte auf einer Säule das eigentliche Exponat thronen (siehe Abbildung 2).  

![](https://raw.githubusercontent.com/cc-education/AnimalSim/master/screenshot_sockel.jpg)
Abbildung 2: Das ursprüngliches Design des Sockels. Der 3D-Druck hätte jedoch zu lange gedauert, sodass ein andere Formder Präsentation gefunden werden musste.

Der Druck dieses Sockels hätte allerdings zwischen 14. Stunden (für den 3D-Drucker unseres Kooperationspartners Stadtbibliothek Köln) und 2 Tagen und 8 Stunden (heimischer amteuerhafter 3D-Drucker) gedauert, sodass aus Zeit-und sicherheitstechnischen Gründen auf einen 3D gedruckten Sockel verzichtet werden musste. 

Ein neuer Ansatz wurde aber schnell in Rücksprache mit Frau Anthes gefunden: eine handelsübliche transparente "Wahblox". Diese konnte unkompliziert bestellt und für unsere angepasst werden (siehe Abbildung 3).

![neuer_Versuch](https://raw.githubusercontent.com/cc-education/AnimalSim/master/IMG_0779_klein.jpg)
Abbildung 3: Zwischenstand des Exponats. Die Wahlbox für unsere Zwecke angepasst. Die MCU der Sensebox und der Feinstaubsensor wurden "frei-schwebend" montiert, um sie in Szene zu setzen. Das Modell wiederum wurde auf der Box montiert. Die Sensorik wurde in diesem Schritt weder montiert noch verkabelt. 

Diese Änderung der ursprünglich geplanten Präsentation bietete zudem jede Menge Chancen. 

Erstens war in diesem Fall das Einsatz-Leistungsverhältnis extrem gut. Neben der einfachen Beschaffung, konnte die Box, die aus Kunststoff besteht, mit einfachsten Mitteln - Dremel, einige Gewindestangen und Muttern - für unsere Zwecke angepasst werden. 

Zweitens steht auf diese Weise der 3D-Druck unseres Modells stärker im Fokus. Wäre der Sockel ebenso mit einem 3D-Drucker produziert worden, wäre der 3D-Druck für einige Benutzer\*innen in den Vordergrund getreten. Unser interaktives Modell soll jedoch stets im Fokus stehen.

Und drittens kann dieser Form eines Sockels die Sensorik und insbesondere die SenseBox als Herzstück des interaktiven Exponats besser präsentiert werden. Anders gesagt: Während es in einer 3D gedruckten Box versteckt worden wäre, ermöglicht eine transparente Box eine ansprechende Ausstellung der microntrollerorientierten Sensorik.