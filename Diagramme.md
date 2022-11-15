# Prozessdiagramme

# BPMN:<br>
Signavio Link:<br>
[B1: Kfz reservieren](https://academic.signavio.com/p/editor?id=fc558a28a2104acba1b6e33adcb5cf91)<br>
[B2: Kfz-Mietvertrag abschließen](https://academic.signavio.com/p/editor?id=2540f982c1964b87b8db425ffcdd3782)<br>
[B3: Kfz zurücknehmen](https://academic.signavio.com/p/editor?id=f6f81b6e48224b1d801d0cb75edd5ea9)<br>
[B4: Kfz-Miete abrechnen ](https://academic.signavio.com/p/editor?id=43af288bea704b8288688e15117aee29)<br>

PDF:<br>
[B1: Kfz reservieren](https://academic.signavio.com/p/editor?id=fc558a28a2104acba1b6e33adcb5cf91) <br>
Kunde wird sich anmelden um den Mietvorgang zu starten, er wird in einem Happy Path ein auto reservieren, die vorhanden ist, danach wird er eine Email bekommen, dass das Auto von type x in einer Zeitraum reserviert wurde.<br>
[B2: Kfz-Mietvertrag abschließen](https://github.com/som-ould/rentalCar/files/8585018/B2.BPMN.pdf)<br>
[B3: Kfz zurücknehmen](https://github.com/som-ould/rentalCar/files/8589486/B3.Kfz.zurucknehmen.BPMN.pdf)<br>
Der Kunde gibt den Mietvertrag bei einem Abgabestationsmitarbeiter ab. Dieser nimmt ihn an und lässt ihn sich vom System anzeigen. Er überprüft den Vertrag und das Dateisystem erstellt ein Rücknahmeprotokoll. In diesem trägt der Mitarbeiter die nutzungsrelevanten Daten ein und druckt anschließend das Protokoll als PDF aus und  händigt es dem Kunden aus.<br>
[B4: Kfz-Miete abrechnen](https://github.com/som-ould/rentalCar/files/8588758/BMPNB4.pdf)<br>
Der Mietvorgang ist abgeschlossen und die Rechnungsstellung kann beginnen. Zuerst wird die Rechnungsart von der Datenverwaltung abgefragt. Das System erstellt und versendet die Rechnung an den Kunden. Das System wartet den Zahlungseingang ab. Falls er bezahlt, endet der Vorgang. Sollte der Kunde die Rechnung innerhalb der Zahlungsfrist nicht begleichen, wird das Mahnwesen ausgelöst und eine Zahlungserinnerung mit einer Terminsetzung versendet. Falls er bezahlt, endet der Vorgang. Wird in der neuen Zahlungsfrist erneut nicht bezahlt, wird ein Mahnschreiben verfasst, es werden Mahngebühren erhoben und es wird ein gerichtliches Mahnverfahren angedroht. Falls er bezahlt, endet der Vorgang. Wird erneut nicht bezahlt, so wird ein gerichtliches  Mahnverfahren eingeleitet.

# **Use Cases:<br>**
Signavio Link:<br>
[B1: Kfz reservieren](https://academic.signavio.com/p/editor?id=e59671b8ab604bc78ee40c3d013894d8)<br>
[B2: Kfz-Mietvertrag abschließen](https://academic.signavio.com/p/editor?id=9ad4d77debac4f64a0033c2c1a560be3)<br>
[B3: Kfz zurücknehmen](https://academic.signavio.com/p/editor?id=cf99fd1605f847a0b73cc05646e04bfe)<br>
[B4: Kfz-Miete abrechnen ](https://academic.signavio.com/p/editor?id=ccd7fd6440ad440caa8b26fdf4c0e4f7)<br><br>
PDF:<br>
[B2: Kfz-Mietvertrag abschließen](https://github.com/som-ould/rentalCar/files/8585047/USE-CASE.B2.pdf)<br>
[B3: KFZ zurücknehmen](https://github.com/som-ould/rentalCar/files/8589165/B3.KFZ.zurucknehmen.pdf)<br>
Der Kunde gibt seinen Mietvertrag an der Abgabestation bei einem Mitarbeiter ab. Das System zeigt den Mietvertrag an und erstellt ein Rücknahmeprotokoll, in dem der Mitarbeiter die nutzungsrelevanten Daten einträgt. Dies kann dann als PDF-Ausdruck erzeugt werden.<br>
[B4: KFZ-Miete abrechnen](https://github.com/som-ould/rentalCar/files/8588846/B4.KFZ-Miete.abrechnen.1.pdf)<br>
Der Kunde gibt zuerst an, ob er eine Sammelrechnung möchte an. Das System erstellt und versendet die Rechnung an den Kunden. Das System überprüft den Zahlungseingang. Sollte der Kunde die Rechnung innerhalb der Zahlungsfrist nicht begleichen, wird das Mahnwesen ausgelöst und eine Zahlungserinnerung mit einer Terminsetzung versendet. Wird in der neuen Zahlungsfrist erneut nicht bezahlt, wird ein Mahnschreiben verfasst, es werden Mahngebühren erhoben und es wird ein gerichtliches Mahnverfahren angedroht. Wird erneut nicht bezahlt, so wird ein gerichtliches Mahnverfahren durchgeführt.<br>
