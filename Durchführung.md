# Durchführung

Der Hackathon und die zugehörige, hier vorliegende Dokumentation ist entsprechend den Phasen eines Living Labs aufgebaut.

## Co-Creation

Abgesehen von der theoretischen Betrachtung, welche in der Vorlesung und dem ersten Teil dieser Dokumentation erfolgte, ist die Ideenfindung ein wichtiger erster Teil eines Hackathons. Aufbauend auf der Problemstellung "Abstreichen von Positionen auf einem Einkaufszettel" werden mit Hilfe eines Brainstormings durch das Projektteam folgende Lösungsansätze vorgeschlagen.

### Manuelles Abhaken 
Wie mit jeder Technologie muss auch für den gegebenen Sachverhalt ein Vorteil in der Adaption bestehen, wenn diese mit bereits bestehenden Lösungen verglichen wird. Aus diesem Grund wird im folgenden der Lösungsansatz beschrieben, durch den das vorliegende Problem aktuell und ohne digitale Unterstützung gelöst wird - manuelles Abhaken.
Dieses Vorgang ist in erster Linie zunächst zeitintensiv und fehleranfällig, jedoch schnell umsetzbar und flexibel. Der Kunde muss nach dem Einkauf seine Liste aktiv mit den gekauften Produkten abgleichen und Positionen auf der Liste abstreichen. Die Systeme Einkaufsliste und Kassensystem kommunizieren hierbei nicht. Daher handelt es sich um keine IoT Lösung. 

### automatische Übermittlung über das Kassensystem

## Exploration

## Experimentation
### Aufbau und Installation des Raspberry Pi 3
Für den Prototypen wurde ein [Raspberry PI 3](https://www.amazon.de/Raspberry-Pi-Official-Desktop-Starter/dp/B01CI58722/ref=sr_1_8?s=computers&ie=UTF8&qid=1528985737&sr=1-8&keywords=raspberry+pi+3) gewählt, da dieser als vollständiger PC verwendet und direkt entwickelt und getestet werden kann. Außerdem sind die entsprechenden Anschlüsse (USB, HDMI, Ethernet) vorhanden, um die erforderliche Peripherie anzuschließen.

Der Raspberry Pi wurde gemäß der beiliegenden Anleitung zusammengebaut und eine USB-Maus und USB-Tastatur angeschlossen. Per HDMI-Kabel wurde ein Bildschirm angeschlossen und ein LAN-Kabel eingesteckt.

Im nächsten Schritt wurde eine microSD-Karte mit Hilfe eines Laptops vorbereitet. Diese wurde zuerst mit der Anwendung "SD Formatter 5.0 for SD/SDHC/SDXC Tool" formatiert, damit sie [beschreibbar wird](http://www.technik-tipps-und-tricks.de/raspberry-pi/raspberry-pi-betriebssystem-installation/raspberry-pi-sd-karte-formatieren/#windows). Gemäß einer [Anleitung](https://praxistipps.chip.de/raspberry-pi-ubuntu-installieren-so-gehts_46394) wurde das Betriebssystem-Image (Ubuntu 16.04) heruntergeladen und auf die microSD-Karte überspielt.
Daraufhin wurde die microSD-Karte in den Raspberry PI gesteckt, der Micro-USB-Netzadapter angeschlossen und der Raspberry Pi startete. Durch die damit angestoßene Ubuntu-Installation wurde von Ubuntu selbst geführt und die Sprache, das Tastaturlayout etc. eingestellt und ein Benutzerkonto angelegt.

### Installation der node.js und mongoDB
Für den vorliegenden Prototypen wurde auf die bereits vorinstallierten Versionen von node.js und der mongoDB zurückgegriffen. Die Funktionsfähigkeit wurde mit einem [Testaufbau überprüft](https://hevodata.com/blog/install-nodejs-with-mongodb-on-ubuntu/).
Die Begründung für die Wahl dieser beiden Komponenten ist in XXXXX beschrieben.

### Installation eines Browsers
Für die Ausführung der Web-Kassenanwendung ist ein Browser notwendig. Hierfür wurde eine aktuelle Version von Chromium installiert, da sich dieser Browser am besten für den Raspberry eignet.

### Installation der USB-Webcam
Nun wurde eine USB-Webcam (Logitech C525) angeschlossen und war direkt funktionsfähig. Dies wurde mit einer kleinen [Webcam Application](http://ask.xmodulo.com/install-usb-webcam-raspberry-pi.html) geprüft. Diese Kamera wurde ausgewählt, da sie ohne zusätzliche Stromversorgung auskommt und FullHD als AUflösung bietet.

### Minimum Viable Product (MVP)

Für die konkrete Realisierung im Rahmen des Hackathons wurde als Minimimum Viable Product (MVP) folgender Inhalt gewählt:
Es soll demonstriert werden, dass
* die Kommunikation zwischen einer Kassenanwendung und einer App zur Einkaufslistenverwaltung realisiert werden kann,
* die App die Einkaufsliste aktualisieren kann und
* sich Nutzer per Barcode identifiziert werden können.
Hierbei wurde auf eine bestehende App (Wunderlist) zurückgegriffen, da diese bereits die Möglichkeit zur Verwaltung von Einkaufslisten bietet und damit nicht neu entwickelt werden muss. Gleiches gilt für die Erstellung von Barcodes, für das auf bestehende Anwendungen zurückgegriffen wurde.
Der Fokus wurde wie beschrieben gewählt, um einen Prototypen zu erstellen, der die Grundfunktionalitäten darstellt und die Basis für weitere Entwicklungen bildet.

## Evaluation

Im Hackathon wurde anhand der bereits beschriebenen Technologien und Vorgehensweise ein Prototyp für den Smart Checkout erstellt. Hierbei wurde festgestellt, dass die Idee grundsätzlich mit heute vorhandener Technologie realisierbar ist.
Bei den Tests mit dem Raspberry PI ist jedoch aufgefallen, dass die CPU-Auslastung sehr hoch ist, sobald die USB-Webcam angeschlossen und in der Kassenanwendung verwendet wird. Dadurch wird auch die Dauer beeinflusst, die bis zur Erkennung des Barcodes benötigt wird.

Um die Idee in die Realität umzusetzen, sind verschiedene weitere Schritte erforderlich:
* Die Einkaufs-App müsste um die Erstellung eines Barcodes ergänzt werden, damit hierüber direkt die Authentifikation erfolgen kann.
* Die Installation auf dem Raspberry Pi müsste in eine bestehende Kassenanwendung integriert werden, die auch die entsprechende Performance hat.
* An den Supermarkt-Kassen müssten Terminals installiert werden, an denen sich die Kunden per Barcode identifizieren und damit das automatische Aktualisieren starten können.

### Smart Object Computer

Im Rahmen von Smart Object Computern werden Computer in Dinge eingebettet, die weiterhin uneingeschränkt ihre ursprüngliche Funktion beibehalten, aber durch die Einbettung weitere Funktionen erhalten und damit zusätzlichen Nutzen generieren. Dabei erfassen Sensoren die Umgebung des Objekts und ermöglichen eine Interaktion.
Im Falle des Smart Checkouts erfasst die Kasse per Barcode-Scanner zum einen die gekauften Produkte und zum anderen den Barcode zur Identifikation des Anwenders. Die Daten werden dann im Hintergrund verarbeitet und mit der Einkaufslisten-App synchronisiert. Dort ist dann die weitere Interaktion mit dem Anwender, der seine aktualisierte Einkaufsliste überprüfen kann.
Die Kasse selbst ist auch weiterhin ohne Benutzer-Identifikation und Synchronisation mit der Einkaufslisten-App im ursprünglichen Anwendungsfall nutzbar.


### Berücksichtigung der IoT-Entwurfsprinzipien
Die in den theoretischen Grundlagen beschriebenen Entwurfsprinzipien wurden wie folgt umgesetzt:
**Unsichtbarkeit**
Für den Anwender sind zur Nutzung des Systems keine weiteren Anwendungen notwendig. Die Integration erfolgt einerseits in ein bestehendes Kassensystem und in eine bestehende Einkaufslisten-App. Gleiches gilt für das Smartphone, das der Anwender i.d.R. bereits im Einsatz hat. Einzig die Identifikation am Kassensystem ist ein neuer Schritt, der durch das System erfordert wird.
**Manueller Vorrang**
Nachdem von der Anwendung die Einkaufsliste überarbeitet wurde, kann der Nutzer die Änderungen wieder rückgängig machen bzw. weitere Änderungen vornehmen. Diese Änderungen überschreiben die automatischen Änderungen.
**Rückkopplung**
Der Nutzer erhält nach dem Aktualisieren der Einkaufsliste eine Push-Benachrichtigung und kann auch in der Einkaufslisten-App selbst die Historie der Änderungen einsehen. Damit sind für den Nutzer die Änderungen, die die Anwendung vorgenommen hat, nachvollziehbar. Dennoch arbeitet das System weitgehend im Hintergrund, der Nutzer interagiert nur bei der Identifikation und der Überprüfung der Änderungen mit der Anwendung.

### IoT Value Driver

Nach Elgar Fleisch gibt es zwei Value Driver im Kontext von Internet of Things:
* Machine-to-Machine (M2M)
* Integration mit Nutzern
Im vorliegenden Projekt handelt es sich um eine Integration mit Nutzern. Grund hierfür ist, dass der Smart Checkout Rückmeldung an den Nutzer gibt, was eingekauft bzw. in der Einkaufsliste abgehakt wurde. Durch eine entsprechende Rückmeldung und Darstellung innerhalb der Einkaufslisten-App wird dem Nutzer der Ablauf sichtbar gemacht und der Nutzer kann den Zustand der (nicht) gekauften Produkte nachvollziehen. Außerdem wird das Verhalten des Nutzers beeinflusst, da damit der nächste Einkauf bereits vorbereitet wird.


