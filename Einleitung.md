## Projektaufgabe

Die anhaltende Digitalisierung unserer Gesellschaft hat mittlerweile viele Teile des Lebens durchdrungen, so auch den Einzelhandel. Die Zeiten, in denen man sich einen Einkaufszettel auf Papier geschrieben hat sind für viele schon lange vorbei. Apps und mobile Geräte haben diesen Platz eingenommen. Obwohl auch die Systeme des Anbieters in den meisten Fällen digital sind, muss der Verbraucher immer noch per Hand Dinge von seinem digitalen Einkaufszettel streichen, nachdem er sie gekauft hat - ein unnötiger, manueller Vorgang.
Ziel dieses Projekts ist es, ein IoT-System zu entwickeln, welches diesen manuellen Schritt digitalisiert und automatisiert.

## Das Team

![](https://github.com/Soley02/IoTBarcodeHHZ/blob/master/Bilder/IMG_3512_namen.JPG)

Das Projektteam besteht aus Studenten des [Herman Hollerith Zentrums](http://www.hhz.de/home/) (Studiengang [Services Computing](http://www.hhz.de/master/services-computing/)), welche dieses Projekt im Rahmen des Wahlfachs "Internet of Things" bearbeiten. Das Team unterteilt sich in die folgenden vier Arbeitsgruppen.

### Entwicklung

![](https://github.com/Soley02/IoTBarcodeHHZ/blob/master/Bilder/IMG_7337.JPG)

Zuständig für die Entwicklung des Proof of Concept (PoC) sind Marcel Boer und Mario Krämer. Sie verproben die Ideen und arbeiten an einem MVP bzw. der Realisierung eines Prototyps. Außerdem wird von ihnen das Vorgehen dokumentiert.

### Modellierung 

![](https://github.com/Soley02/IoTBarcodeHHZ/blob/master/Bilder/IMG_7304.JPG)

Zusätzlich zur technischen Evaluation ist es die Aufgabe des Projektteams den vorliegenden Sachverhalt aus einer Makroperspektive zu beleuchten. Marcus Friedrich und Jan Niclas Weiss sind dafür zuständig, verschiedene Varianten zur Problemlösung zu definieren.

### Dokumentation

![](https://github.com/Soley02/IoTBarcodeHHZ/blob/master/Bilder/IMG_7306.JPG)

Damit der Hackathon Früchte tragen kann, muss das Erarbeitete dokumentiert werden. Der Weg von den ersten Ideen bis zum fertigen PoC wird von Philipp Noack und M. Soleyman Fazeli niedergeschrieben. 

## Konzept

In Anbetracht der gegebenen Problemstellung muss ein Weg gefunden werden, die beim Einkauf erfassten Produkte direkt ohne manuelles Abgleichen von der Liste zu streichen. Hierfür müssen die Informationen digital vorliegen.
Über das Kassensystem wird dies bereits erreicht, indem Barcodes eingescannt werden (1). Folglich ist das Kassensystem bereits mit einem Barcodescanner und einer Software, welche diese interpretieren kann ausgestattet. Um auf bestehende Ressourcen zugreifen zu können, setzt auch das vorliegende Konzept auf Barcodes. 

Im nächsten Schritt muss daran gearbeitet werden, die gesammelten Daten mit der Liste des Kunden abzugleichen. Auch dies kann über einen Barcode realisiert werden, welcher über das Kassensystem gescannt wird (2). Dieser Barcode verweist auf die Kundeninformationen und wird durch dessen Smartphone erzeugt. Anhand dieses Verweises wird ein Endpoint definiert (3), an welchen die Daten zum aktuellen Einkauf gesendet werden.

Im letzten Schritt müssen diese Daten nun mit der Liste des Kunden abgeglichen werden (4). Die einzige Einschränkung für die Applikation, welche die Liste verwaltet besteht darin, dass sie eine von außen erreichbare API anbieten muss. Eine solche App ist Wunderlist. Daten die über diesen Weg an Wunderlist gesendet werden, werden über eine Funktion der API von der Liste gestrichen. 

Optional kann der Kunde nach dem Abgleich der Listen diese manuell bearbeiten und somit eventuelle Fehleinträge korrigieren (5).

![](https://github.com/Soley02/IoTBarcodeHHZ/blob/master/Bilder/manuelles%20abhaken.PNG)

## Projektorganisation

Zur Unterstützung der Projektorganisation wird [Trello](https://trello.com) verwendet. Dort wurden zu Beginn die ersten Aufgaben eingetragen, die nach und nach erweitert wurden. Außerdem wurden dort die Zuständigkeiten hinterlegt und der Status der Aufgaben verfolgt.

Zur Dokumentation der Projektarbeit und Projektergebnisse wird [GitHub](https://github.com) verwendet. Hier wurden das Team vorgestellt und das Vorgehen, die theoretischen Grundlagen und die Ergebnisse dokumentiert.