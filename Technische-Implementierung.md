## Verwendete Hardware
* Controller: [Raspberry PI 3](https://www.amazon.de/Raspberry-Pi-Official-Desktop-Starter/dp/B01CI58722/ref=sr_1_8?s=computers&ie=UTF8&qid=1528985737) mit Ubuntu 16.04
* Sensor: USB-Webcam [Logitech C525](https://www.logitech.com/de-de/product/hd-webcam-c525)
* Eingabegeräte: USB-Tastatur und USB-Maus
* Monitor mit HDMI-Anschluss

## Netzwerk
In der folgenden Grafik wird dargestellt, auf welche bestehenden Protokolle und Standards im Zusammenhang mit dem Netzwerk zurückgegriffen wird.
![Netzwerk](https://github.com/Soley02/IoTBarcodeHHZ/blob/master/Bilder/Netzwerk.JPG)

Die Synchronisation zwischen Smartphone/App und Kassenanwendung erfolgt per TCP/IP.
Das Smartphone bzw. die Kassenanwendung kann über verschiedene Lower Layer angeschlossen sein.
Im MVP ist das Smartphone mit dem Wi-Fi verbunden und die Kassenanwendung per Ethernet angeschlossen.

Zwischen Smartphone und USB-Webcam besteht eine Point-to-Point Verbindung, die Ad-hoc aufgebaut wird, sobald ein Barcode zur Identifikation vor die Kamera gehalten wird.
Zwischen Kamera und Kassensystem (und den daran anknüpfenden Systemen) liegt eine ständig aufgebaute Netzwerkinfrastruktur vor.