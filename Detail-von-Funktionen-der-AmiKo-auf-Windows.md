## Rezept

1. Bestehende Adressen vom Windows User importieren via dem [Peoples App](https://www.microsoft.com/en-us/store/p/microsoft-people/9nblggh10pg8?activetab=pivot%3aoverviewtab#).
1. Übernommene Adresse im AmiKo-Adressbuch speichern in einer Sqlite DB.
1. Gespeicherte Adresse im AmiKo Adressbuch muss editierbar ![editierbar](http://dev.ywesee.com/uploads/att/Patientenverwaltung.png) sein. 
1. Jede Adresse im AmiKo Adressbuch hat einen Hash. So können bei Importieren von Rezepten doppelte Rezeptbuch-Einträge verhindert werden.
1. Arztadresse verwalten mit Unterschrift Möglichkeit von Image oder Unterschrift via der Maus.
1. Patienten eine oder mehrere Packungen zuweisen.
1. Packung wird via _Klick auf Packung_ hinzugefügt. ![Packung hinzufügen.](http://dev.ywesee.com/uploads/att/Packung_hinzufuegen.png) Packungen auf Windows können schon einzeln angeklickt werden.
1. Jeder Packung eine Bemerkung hinzufügen können. ![Bemerkung der Packung hinzufügen.](http://dev.ywesee.com/uploads/att/Bemerkung_pro_Packung.png)
1. Rezept mit Arztadresse, Patientenaddresse, Packungen und Bemerkungen in einem .amk File speichern.
1. Beim bestehenden Rezept muss man die Patientenadresse austauschen können. Wenn man Speichern klickt, kann man das Rezept entweder überschreiben oder als neues Rezept speichern. Beides generiert einen neuen Hash.
1. Rezept muss als `.amk` Attachment im Mail-Programm geöffnet werden können. Betreff und Body müssen wie folgt ausgefüllt ![werden.](http://dev.ywesee.com/uploads/att/Mail_Subject_Body.png).
1. AMK Files werden pro Patient historisiert, neuestes File ist immer zuoberst rechts, ![siehe](http://dev.ywesee.com/uploads/att/Rezeptarchiv.png).
1. AMK Files müssen per Drag and Drop importiert oder exportiert werden können.
1. Doppelklicken auf ein `.amk` File öffnet das AMK File im AmiKo/CoMed auf Windows.
1. _Interaktionen überprüfen_ nimmt den User zu der ausgefüllten Interaktions-Anicht.

## Release

1. AmiKo/CoMed.Appx Datei erstellen mit VisualStudio Community Edition. Die .appx Datei wird dann in den Windows-Store hochgeladen.
1. AmiKo/CoMed funkzioniert mit .net `4.7.1` auf Windows. Issues [#1](https://github.com/zdavatz/amiko_csharp/issues/1) [#2](https://github.com/zdavatz/amiko_csharp/issues/2) [#3](https://github.com/zdavatz/amiko_csharp/issues/4) und [#4](https://github.com/zdavatz/amiko_csharp/issues/4).

## Print

1. [Print-Ansicht](https://github.com/zdavatz/amiko_csharp/files/2008858/RZ_2018-05-15T205210.pdf) Beispiel von macOS.

## Label

1. Ein Label ausdrucken mit diesem [Drucker](https://www.amazon.co.jp/SANFORD-BRANDS-1752265-DYMO%E7%A4%BE-%E3%83%A9%E3%83%99%E3%83%AB%E3%83%A9%E3%82%A4%E3%82%BF%E3%83%BC450%E3%82%BF%E3%83%BC%E3%83%9C-%E9%AB%98%E9%80%9F%E3%83%A9%E3%83%99%E3%83%AB%E3%83%97%E3%83%AA%E3%83%B3%E3%82%BF/dp/B0027JIIKQ). Ein Label besteht nur aus einem Medikament und dessen Einnahmeanweisung. Das Label (`PONSTAN filmtabs 500 mg 100 stk, EFP 13.26, PP 27.50 [B, SL, SB 20%, O]`und `Einnahmeanweisung-Text`) wird dann auf die Medikamentenpackung geklebt. Ein [Beispiel](https://user-images.githubusercontent.com/4953/39812895-b6297750-538e-11e8-9630-4ae7e9850533.JPG) einer Etikette. Ein Beispiel einer [gedruckten](https://user-images.githubusercontent.com/4953/39855565-b55cd36e-542c-11e8-977e-7fea781c3cb2.png) Etikette.
1. SmartCard Leser von [Xystec](http://www.xystec.info/USB-Chipkartenleser-HBCI-faehig-Smart-Card-PX-8935-919.shtml#downloads) verwendet den Standard [7816-4](https://www.ech.ch/alfresco/s/ech/download?nodeid=487d3aac-fe76-44c0-a9b1-38a901cc37cd). Reader einstecken und auf Mac [`pcsctext`](http://b2b.ktnet.com.tw/Upload/LinkDownload/KTHCROATM003BK/AU9540,9560_pkg_for_MAC_InstallManual_20170928.pdf) eingeben. Mit Linux-Bash müssen die folgenden Pakete installiert werden: `pcsc-lite`, `opensc`. Danach kann man mit `opensc-explorer` via der console die Daten anschauen. Siehe [#19](https://github.com/zdavatz/amiko-osx/issues/19#issuecomment-390398232) von macOS. Die relevanten Daten sind in **2F06**. Der technische Beschrieb für [Schweizer SmartCards](https://github.com/zdavatz/amiko-osx/files/2018228/Implementierungsanleitung.fur.die.Versichertenkarte.nach.eCH-0064.der.SASIS.AG.pdf) ist sehr nützlich.