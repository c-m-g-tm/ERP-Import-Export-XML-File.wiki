Welcome to the ERP-Import-Export-XML-File wiki!

ERP Import Keyword

XML NC File #PROC

Vorwort
Importschnittstellen ermöglichen es Daten aus anderen Systemen in die ERP-Software zu überführen und diese dort zu verarbeiten. Exportschnittstellen hingegen sorgen dafür, dass Daten aus der ERP-Software in andere Systeme und Anwendungen überführt und dort weiterverarbeitet werden können.

Für was steht die Abkürzung ERP?
Enterprise Resource Planning (ERP) umfasst alle Kernprozesse, die zur Führung eines Unternehmens notwendig sind: Finanzen, Personalwesen, Fertigung, Logistik, Services, Beschaffung und andere. Bereits einfache ERP-Software hilft, all diese Prozesse in einem integrierten System zu verwalten.

Beispiel ERP Import XML im JMS PL Fertigungsauftrag
JMS PL Fertigungsauftrag 1

![grafik](https://github.com/user-attachments/assets/0e70e11a-64b4-411e-84a0-08d7f4d90cc4)


Das Haupt NC File & Unterprogramme sowie Name des Auftrages, Datum, Zeit, Produktname, Geplante Laufzeit werden Importiert.

Einstellungen im JMS PL ERP Schnittstelle & Verzeichnisse

Date Exchange Schnittstelle:
DataExchange 

![grafik](https://github.com/user-attachments/assets/6fd23255-64f5-4718-92b3-fc09699e5ace)

DataExchange 

![grafik](https://github.com/user-attachments/assets/39da68ad-50e3-448c-b6ad-84a879027f3b)


![grafik](https://github.com/user-attachments/assets/4670369a-035b-4ef0-81df-086b0244f1ef)

![grafik](https://github.com/user-attachments/assets/e84d9beb-91f1-40a9-89a4-770b5329e59f)

Ordner Struktur muss vorhanden sein.

![grafik](https://github.com/user-attachments/assets/b8a29b81-773e-4cb7-a4d1-4984312fcd41)

![grafik](https://github.com/user-attachments/assets/ac6ef2af-716c-455a-84c4-d6f887507a76)

Ordner die vorhanden sein müssen:
Beispiel
C\:temp\ERPIn			Unter Ordner: \XML      &    \NC
C:\temp\ERPOut	


ERPIn – der Ordner wo die XML Daten Verarbeitet werden:

![grafik](https://github.com/user-attachments/assets/1cd901a2-d81e-4046-885e-fd4025063bfe)

Hier wird das File abgelegt das immer gleich heißen muss – emcimport.xml
Wenn es Verarbeitet wurde wird ein result File erstellt – emcimoprt.xml.result
In diesem File emcimoprt.xml.result kann dann ersehen werden ob der Import geklappt hat.
<?xml version="1.0" encoding="utf-8"?>
<EMC2ERP>
  <Order Name="C30_DEMO">
    <Status>OK</Status>
    <Description></Description>
  </Order>
</EMC2ERP>

ERPIn – NC File Ordner

Hier müssen unter C:\temp\ERPIn\NC\...C30_DEMO\*.H die NC.H Files hingesendet werden bevor man das emcimport.xml sendet.

NC.H File Struktur - #PROC
Beispiel:

![grafik](https://github.com/user-attachments/assets/ccabf966-883f-4912-a244-8859ccd2c03e)

0 BEGIN PGM C30_DEMO MM
;HEADER_BEGIN
;#PROG=Z:\7555\nc_c30_ra\DEMO_01.H#
;#PROG=Z:\7555\nc_c30_ra\DEMO_02.H#
;#PROG=Z:\7555\nc_c30_ra\DEMO_03.H#
;#PROG=Z:\7555\nc_c30_ra\DEMO_04.H#
;#PROG=Z:\7555\nc_c30_ra\DEMO_05.H#
;HEADER_END

;---------- EXECUTE FILE -------------------------
4  ;   Nullpunkt - Preset setzen
5  CYCL DEF 247 BEZUGSPUNKT SETZEN ~
    Q339=+1    ;BEZUGSPUNKT-NUMMER


![grafik](https://github.com/user-attachments/assets/3c663c29-cf00-47bc-bf33-a511ee8f1ae3)


Wird hier abgelegt:

![grafik](https://github.com/user-attachments/assets/679bb518-97f6-4a1c-8b6d-8869d76e584c)

![grafik](https://github.com/user-attachments/assets/4b697fb6-99fa-4941-83b8-cbba1e38e953)

Wenn alles gesendet wurde, werden die Daten im JMS PL Fertigungsauftrag Übernommen bzw. hinzugefügt.

![grafik](https://github.com/user-attachments/assets/9a30bbb0-951e-4bcc-9d86-83aa63cb4aca)

Das eigentliche NC – XML Keywort Programm – extern

![grafik](https://github.com/user-attachments/assets/a64b0b94-1e88-412c-bde3-2bd7e6010b12)

Import des NC Files
Button Browse… wählen Sie z.B. C30_DEMO.h aus.

![grafik](https://github.com/user-attachments/assets/c230e389-9ccc-4c77-a707-52a76c07ccc0)

Button Öffnen.

![grafik](https://github.com/user-attachments/assets/20d37a77-ff69-40af-b831-0671433d15ca)

File wurde Importiert

![grafik](https://github.com/user-attachments/assets/342862a6-c741-429f-a88f-db8208e9fa48)

Tragen Sie die Bearbeitungszeit & Geplante Stückzahl & Maschine ein (hier eindeutigen Maschinenname eintragen der auch im JMS PL Vorhanden bzw. Eingetragen ist eintragen) & Arbeitsprozess lassen sie auf Milling stehen.

![grafik](https://github.com/user-attachments/assets/b10488e2-958c-4ffc-a965-851431f1e271)

Jetzt wenn sie alles eingetragen haben betätigen sie den XML Write Button.

![grafik](https://github.com/user-attachments/assets/bf25425f-2286-445b-bbc7-d2fd8cd80095)

Der Dateiname ist für sie schon vorgewählt. (Ändern Sie diesen dann in emcimport.xml)
Wenn alles exportiert wurde sehen sie das erstellte File 
![grafik](https://github.com/user-attachments/assets/e89a6954-ca9f-42cf-b29d-3c97523c3260)

<?xml version="1.0" encoding="utf-8"?>
<ERP2EMC>
  <Order Name="C30_DEMO">
    <PlannedQuantity>5</PlannedQuantity>
    <PlannedManufacturingDate>2024-09-27T08:33:56</PlannedManufacturingDate>
    <ManufacturingProcessClassification>process://Manufacturing/Milling</ManufacturingProcessClassification>
    <Operations>
      <Operation>
        <ResourceGroup>Maschine 1</ResourceGroup>
        <PlannedRuntimeInMinutes>60</PlannedRuntimeInMinutes>
        <MainNcProgram>C30_DEMO.h</MainNcProgram>
        <SubPrograms>
          <SubProgram>DEMO_01.H</SubProgram>
          <SubProgram>DEMO_02.H</SubProgram>
          <SubProgram>DEMO_03.H</SubProgram>
          <SubProgram>DEMO_04.H</SubProgram>
          <SubProgram>DEMO_05.H</SubProgram>
        </SubPrograms>
      </Operation>
    </Operations>
  </Order>
</ERP2EMC>


![grafik](https://github.com/user-attachments/assets/bb5cd04d-11ea-4603-8056-7fcc25b8999b)




