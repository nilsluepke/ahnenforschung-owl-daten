# Ahnenforschung OWL – Daten

In diesem Repository stelle ich Transkriptionen zu den digitalen Beständen diverser Archive aus NRW bereit. Damit ist es möglich, die bisher nur als Scan vorliegenden Datenbestände im Volltext zu durchsuchen.

Dieses Projekt ist u.a. aufgrund der digitalisierten Bestände des Landesarchiv NRW und der LLB Detmold möglich, welche die Inhalte zur freien Nutzung veröffentlichen (mehr dazu unter den Quellen).

Die Digitalisate wurden mithilfe künstlicher Intelligenz transkribiert. Entsprechend kann es bei der Erkennung von Texten zu Fehlern kommen.

Aktuell fokussiere ich mich auf Bestände, die sich um meine Heimatstadt Lemgo drehen. Perspektivisch ist die Erweiterung um weitere Bestände geplant.

Hinweis: Diese Readme-Datei wurde von mir selbst geschrieben. Große Teile der Workflows und insbesondere auch die Transkriptionen selbst wurden mithilfe generativer KI erzeugt.

## Technischer Aufbau

Die Transkriptionen werden im ALTO-XML Format bereitgestellt. Die originalen Scans, die sich auf Servern des LAV NRW befinden, werden in jeder XML-Datei referenziert. Um Speicherplatz zu sparen, enthält dieses Repo keine Kopien der Bilder.
Für die Ansicht der Dateien benötigen Sie eine Software, die ALTO-XML Dateien visualisieren kann.

Alle Bestände lassen sich auch im Viewer unter [ahnenforschung.nilsluepke.de](https://ahnenforschung.nilsluepke.de/) durchsuchen.

## Bestände

Derzeit sind folgende Bestände verfügbar:

| Ordner | Signatur | Titel | Laufzeit | Aufnahmen | Digitalisate |
|---|---|---|---|---:|---|
| `Landesarchiv_NRW/Abteilung_OWL/L_92_Z_Nr_1447` | L 92 Z Nr. 1447 | [Volkszählung der Stadt Lemgo (Bestand L 92 Z: Lippische Rentkammer – Kammer- und Amtsrechnungen)](https://ahnenforschung.nilsluepke.de/bestand.php?pfad=Landesarchiv_NRW/Abteilung_OWL/L_92_Z_Nr_1447) | 1776 | 21 | [METS](https://www.landesarchiv-nrw.de/digitalisate/Abt_Ostwestfalen-Lippe/L92Z/~014/01447/mets.xml) |
| `Landesarchiv_NRW/Abteilung_OWL/Kirchenbuchkartei_Brake` | KB-Kartei Brake | [Kirchenbuch-Kartei Brake](https://ahnenforschung.nilsluepke.de/bestand.php?pfad=Landesarchiv_NRW/Abteilung_OWL/Kirchenbuchkartei_Brake) | 1637–1968 | 22.536 | [Landesarchiv NRW](https://www.landesarchiv-nrw.de/digitalisate/Abt_Ostwestfalen-Lippe/Findmittel/Kirchenbuch-Kartei/Brake.html) |
| `Landesarchiv_NRW/Abteilung_OWL/Kirchenbuchkartei_Hohenhausen` | KB-Kartei Hohenhausen | [Kirchenbuch-Kartei Hohenhausen](https://ahnenforschung.nilsluepke.de/bestand.php?pfad=Landesarchiv_NRW/Abteilung_OWL/Kirchenbuchkartei_Hohenhausen) | 1678–1886 | 16.318 | [Landesarchiv NRW](https://www.landesarchiv-nrw.de/digitalisate/Abt_Ostwestfalen-Lippe/Findmittel/Kirchenbuch-Kartei/Hohenhausen.html) |
| `Landesarchiv_NRW/Abteilung_OWL/Kirchenbuchkartei_Lemgo_St_Johann` | KB-Kartei Lemgo St. Johann | [Kirchenbuch-Kartei Lemgo St. Johann](https://ahnenforschung.nilsluepke.de/bestand.php?pfad=Landesarchiv_NRW/Abteilung_OWL/Kirchenbuchkartei_Lemgo_St_Johann) | 1670–1966 | 13.141 | [Landesarchiv NRW](https://www.landesarchiv-nrw.de/digitalisate/Abt_Ostwestfalen-Lippe/Findmittel/Kirchenbuch-Kartei/Lemgo_St_Johann.html) |
| `Landesarchiv_NRW/Abteilung_OWL/Kirchenbuchkartei_Lemgo_St_Marien` | KB-Kartei Lemgo St. Marien | [Kirchenbuch-Kartei Lemgo St. Marien](https://ahnenforschung.nilsluepke.de/bestand.php?pfad=Landesarchiv_NRW/Abteilung_OWL/Kirchenbuchkartei_Lemgo_St_Marien) | 1769–1780 | 736 | [Landesarchiv NRW](https://www.landesarchiv-nrw.de/digitalisate/Abt_Ostwestfalen-Lippe/Findmittel/Kirchenbuch-Kartei/Lemgo_St_Marien.html) |
| `Landesarchiv_NRW/Abteilung_OWL/Kirchenbuchkartei_Lemgo_St_Nicolai` | KB-Kartei Lemgo St. Nicolai | [Kirchenbuch-Kartei Lemgo St. Nicolai](https://ahnenforschung.nilsluepke.de/bestand.php?pfad=Landesarchiv_NRW/Abteilung_OWL/Kirchenbuchkartei_Lemgo_St_Nicolai) | 1720–1879 | 5.762 | [Landesarchiv NRW](https://www.landesarchiv-nrw.de/digitalisate/Abt_Ostwestfalen-Lippe/Findmittel/Kirchenbuch-Kartei/Lemgo_St_Nicola.html) |
| `Landesarchiv_NRW/Abteilung_OWL/Kirchenbuchkartei_Lieme` | KB-Kartei Lieme | [Kirchenbuch-Kartei Lieme](https://ahnenforschung.nilsluepke.de/bestand.php?pfad=Landesarchiv_NRW/Abteilung_OWL/Kirchenbuchkartei_Lieme) | 1712–1911 | 13.802 | [Landesarchiv NRW](https://www.landesarchiv-nrw.de/digitalisate/Abt_Ostwestfalen-Lippe/Findmittel/Kirchenbuch-Kartei/Lieme.html) |
| `Lippische_Landesbibliothek_Detmold/LH_107_1901` | LH 107 | [Adreßbuch für das Fürstenthum Lippe](https://ahnenforschung.nilsluepke.de/bestand.php?pfad=Lippische_Landesbibliothek_Detmold/LH_107_1901) | 1901 | 500 | [LLB Detmold](https://nbn-resolving.org/urn:nbn:de:hbz:51:1-4371) |


## Lizenz

**Transkriptionen** (alle Dateien in diesem Repository): © Nils Lüpke, Lizenz
[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.de) (siehe `LICENSE`).

**Digitalisate** (nicht enthalten): Landesarchiv NRW, Abteilung Ostwestfalen-Lippe, Lizenz
[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.de), siehe die Nutzungsbedingungen des Landesarchivs
[Download und Weitergabe von Digitalisaten](https://www.archive.nrw.de/sites/default/files/media/files/Download_und_Weitergabe_von_Digitalisaten_finalALB_2020_05_11.pdf). Bei Verwendung bitte Archiv und Signatur
angeben, z. B. „Landesarchiv NRW Abteilung Ostwestfalen-Lippe, L 92 Z Nr. 1447“.

**Adreßbuch 1901** (nicht enthalten): Lippische Landesbibliothek Detmold, LH 107. Die Bibliothek stellt das Digitalisat frei zugänglich bereit („free access“).

**Koordinaten** (im Adreßbuch 1901 zu den Anschriften hinterlegt, als `NamedEntityTag` je Anschrift): Geodaten © [OpenStreetMap-Mitwirkende](https://www.openstreetmap.org/copyright), Lizenz ODbL.
