Abgesehen von der theoretischen Betrachtung, welche in der Vorlesung und dem ersten Teil dieser Dokumentation erfolgte, ist die Ideenfindung ein wichtiger erster Teil eines Hackathons. Aufbauend auf der Problemstellung "Abstreichen von Positionen auf einem Einkaufszettel" werden mit Hilfe eines Brainstormings durch das Projektteam folgende Lösungsansätze vorgeschlagen.

## Manuelles Abhaken

Wie mit jeder Technologie muss auch für den gegebenen Sachverhalt ein Vorteil in der Adaption bestehen, wenn diese mit bereits bestehenden Lösungen verglichen wird. Aus diesem Grund wird im folgenden der Lösungsansatz beschrieben, durch den das vorliegende Problem aktuell und ohne digitale Unterstützung gelöst wird - manuelles Abhaken. Dieses Vorgang ist in erster Linie zunächst zeitintensiv und fehleranfällig, jedoch schnell umsetzbar und flexibel. Der Kunde muss nach dem Einkauf seine Liste aktiv mit den gekauften Produkten abgleichen und Positionen auf der Liste abstreichen. Die Systeme Einkaufsliste und Kassensystem kommunizieren hierbei nicht. Daher handelt es sich um keine IoT Lösung.

## Übertragung durch das Kassensystem

Im Kassensystem liegen die gesammelten Informationen über den Einkauf ohnehin vor. Es ist demnach naheliegend diese Informationen direkt über dieses System an die Applikation zu senden, welche die Einkaufsliste des Kunden verwaltet. Hierfür muss das Kassensystem so erweitert werden, dass sie ihre Informationen über ein Internetprotokoll wie etwa HTTP versenden kann. Auch muss es eine Möglichkeit für den Kunden geben, über die er sich bei diesem erweiterten System anmelden kann. Darauf aufbauend muss die Applikation der Einkaufsliste eine Schnittstelle bieten, über welche die Einkaufsdaten übergeben werden können. Die zuvor beschriebene Anmeldung durch den Kunden liefert dabei Informationen zu der verwendeten App und ihrer Schnittstelle.   

## Einscannen von QR-Codes

Die zuvor besprochene Variante hat einen zentralen Nachteil: Das Kassensystem muss verändert werden. Alternativ könnte ein zweites, parallel agierendes System installiert werden


## Auswahl
Softwareupdate ist einfacher als ein Hardwareupdate