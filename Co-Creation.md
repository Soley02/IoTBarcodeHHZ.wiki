Abgesehen von der theoretischen Betrachtung, welche in der Vorlesung und dem ersten Teil dieser Dokumentation erfolgte, ist die Ideenfindung ein wichtiger erster Teil eines Hackathons. Aufbauend auf der Problemstellung "Abstreichen von Positionen auf einem Einkaufszettel" werden mit Hilfe eines Brainstormings durch das Projektteam folgende Lösungsansätze vorgeschlagen. Jeder dieser Ansätze versucht folgende Frage zu beantworten: Wie können Informationen des Einkaufs zur Applikation, welche die Einkaufsliste verwaltet, gesendet werden?

## Manuelles Abhaken

Wie mit jeder Technologie muss auch für den gegebenen Sachverhalt ein Vorteil in der Adaption bestehen, wenn diese mit bereits bestehenden Lösungen verglichen wird. Aus diesem Grund wird im folgenden der Lösungsansatz beschrieben, durch den das vorliegende Problem aktuell und ohne digitale Unterstützung gelöst wird - manuelles Abhaken. Dieses Vorgang ist in erster Linie zunächst zeitintensiv und fehleranfällig, jedoch schnell umsetzbar und flexibel. Der Kunde muss nach dem Einkauf seine Liste aktiv mit den gekauften Produkten abgleichen und Positionen auf der Liste abstreichen. Die Systeme Einkaufsliste und Kassensystem kommunizieren hierbei nicht. Daher handelt es sich um keine IoT Lösung.

![](https://github.com/Soley02/IoTBarcodeHHZ/blob/master/Bilder/manuelles%20abhaken.PNG)

## Übertragung durch das Kassensystem

Im Kassensystem liegen die gesammelten Informationen über den Einkauf ohnehin vor. Es ist demnach naheliegend diese Informationen direkt über dieses System an die Applikation zu senden, welche die Einkaufsliste des Kunden verwaltet. Hierfür muss das Kassensystem so erweitert werden, dass sie ihre Informationen über ein Internetprotokoll wie etwa HTTP versenden kann. Auch muss es eine Möglichkeit für den Kunden geben, über die er sich bei diesem erweiterten System anmelden kann. Darauf aufbauend muss die Applikation der Einkaufsliste eine Schnittstelle bieten, über welche die Einkaufsdaten übergeben werden können. Die zuvor beschriebene Anmeldung durch den Kunden liefert dabei Informationen zu der verwendeten App und ihrer Schnittstelle.   

![](https://github.com/Soley02/IoTBarcodeHHZ/blob/master/Bilder/abhaken%20durch%20Kassensystem.PNG)

## Einscannen von QR-Codes

Die zuvor besprochene Variante hat einen zentralen Nachteil: Das Kassensystem muss verändert werden. Alternativ könnte ein zweites, parallel agierendes System installiert werden. Dieses müsste erkennen können, welche Produkte abkassiert werden, beispielsweise über eine Kamera oder einen weiteren Scanner. Sobald der Einkauf abgeschlossen ist, erzeugt das System einen Code, den der Kunde einscannen kann. Der Code (beispielsweise ein QR-Code), welcher auf einem separaten Bildschirm angezeigt werden kann, enthält die Informationen des aktuellen Einkaufs. Das Scannen des Codes erfolgt nun direkt aus der Einkaufsapp des Kunden, welche den Einkauf mit der Liste vergleicht. Demnach wird in diesem Fall nur die App, welche die Einkaufsliste vergleicht, erweitert, sowie ein zusätzliches System im Laden installiert. 

![](https://github.com/Soley02/IoTBarcodeHHZ/blob/master/Bilder/QR-Code%20einscannen.PNG)


## Auswahl
Softwareupdate ist einfacher als ein Hardwareupdate