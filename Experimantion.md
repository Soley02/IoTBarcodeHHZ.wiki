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