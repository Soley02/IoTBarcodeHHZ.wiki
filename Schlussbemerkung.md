## Zusammenfassung
Im Rahmen des Hackathons wurde gezeigt, dass ein Smart Checkout grundsätzlich möglich ist. Hierfür wurde eine technische Implementierung mit Unterstützung eines Raspberry Pi 3 und einer USB-Webcam konzipiert und realisiert.
Dennoch wurde deutlich, dass für eine Umsetzung im produktiven Betrieb noch einige Anpassungen erforderlich sind, die im Folgenden beschrieben werden.

Ein abschließendes Video über den Prozess des Smart Checkouts kann durch Klicken auf das unterstehende Bild aufgerufen werden. Das Video zeigt, dass durch die Anreicherung der Kasse als physisches Objekt mit digitalen Services die Kasse als intelligent wahrgenommen wird.

[![](https://github.com/Soley02/IoTBarcodeHHZ/blob/master/Bilder/Screenshot_Video.png)](https://www.youtube.com/watch?v=pkSWvLYcgFc)


## Ausblick

Die aktuelle Implementation im Rahmen des MVP erlaubt nur ein 1:1 **Mapping** zwischen Produkten auf der Einkaufsliste und der Rückmeldung des Kassensystems. Dies bedeutet, dass durch den Kauf des Produktes "Milch", der Eintrag "Milch" abgehakt wird; nicht jedoch der Eintrag "H-Milch" oder "Frischmilch".
Um dies für den produktiven Einsatz zu erweitern, existieren zwei Möglichkeiten;
* Erweiterung des Mappings, beispielsweise mit Machine Learning Unterstützung.
* Nur bestimmte Produkte können auf die Einkaufsliste gesetzt werden. Hier ist beispielsweise eine Verbindung mit dem Warenwirtschaftssystems eines (oder mehrerer) Supermarkts sinnvoll, damit nur die dort angebotenen Produkte ausgewählt werden können.

Aus Sicht der Anwender erscheint aktuell die erste Variante als gewinnbringender. Hiermit ist es dem Anwender möglich, eine Einkaufsliste für alle Supermärkte zu erstellen, wodurch durch Machine Learning die entsprechenden Einträge abgehakt werden.
Dies ist jedoch beispielsweise durch eine Martkbefragung weiter zu analyisieren, um letztlich einen Smart Checkout anzubieten, der sowohl von den Unternehmen, als auch den Kunden angenommen wird.

Ein weiterer offener Punkt ist die Verarbeitung von **Mengenangaben**. Im MVP wird eine eventuelle Mengenangabe nicht berücksichtigt. Dies ist im nächsten Schritt ebenfalls zu erarbeiten und einzubinden.

**Message Broker**
