Im Wiki sind Anleitungen, Tipps und Tricks zur Vorlage zu finden.

## Struktur der Dateien
| Datei / Ordner| Zweck | Muss ich das bearbeiten? |
| --------------| ----- | ------------------------ |
| config/       | Konfigurationsdateien für das Projekt ||
| config/arialFHGR.cls | Konfigurationen für die Arial Version der Vorlage | nein |
| config/metadata.tex | Erfassen der Metadaten (Autor:innen, Titel der Arbeit, usw.) | ja |
| config/preamble.tex | Projektkonfigurationen | nein |
| config/timesFHGR.cls | Konfigurationen für Times New Roman Version der Vorlage | nein |
| content/ | In diesem Verzeichnis findet die eigentliche Schreibarbeit statt. |
| content/00_assets/ | Bilder und Quellenverzeichnis |
| content/00_assets/alpendohle.jpg | Beispielbild | kann gelöscht werden |
| contents/00_assets/quellen.bib | BibLaTeX Datei mit Quellen (z. B. via [Zotero / Mendeley](https://www.overleaf.com/learn/how-to/How_to_link_your_Overleaf_account_to_Mendeley_and_Zotero)) | ja |
| contents/00_assets/unterschrift.png | Bsp. für Unterschrift in der Selbständigkeitserklärung | ja |
| contents/01_vorspann/ | Teile bis vor dem Inhaltsverzeichnis |
| contents/01_vorspann/01.1a_titelblatt.tex | Titelblatt für Studienarbeit. Inhalt wird durch `config/metadata.tex` verändert | manchmal ([mehrere Autor:innen](https://github.com/giodi/Vorlage-FHGR/wiki/Anpassungen-bei-mehreren-Autor:innen)) |
| contents/01_vorspann/01.1b_titelblatt.tex | Titelblatt für Abschlussarbeiten. Inhalt wird durch `config/metadata.tex` verändert | manchmal ([mehrere Autor:innen](https://github.com/giodi/Vorlage-FHGR/wiki/Anpassungen-bei-mehreren-Autor:innen)) |
| contents/01_vorspann/01.2_abstract | Abstract der Arbeit. Bei Nichtgebrauch Datei löschen und in `main.tex` die Zeile `\include{content/01_vorspann/01.2_abstract}` ebenfalls löschen. | ja |
| contents/01_vorspann/01.3_vorwort.tex | Vorwort der Arbeit. Bei Nichtgebrauch Datei löschen und in `main.tex` die Zeile `\include{content/01_vorspann/01.3_vorwort}` ebenfalls löschen.| ja |
| contents/01_vorspann/01.4_abkuerzungsverzeichnis.tex | Zur Definition von Akronymen oder Glossareinträgen. | ja |
| content/02_textteil/| Hier befindet sich der eigentliche Inhalt der Arbeit. Die Dateien, die in diesem Verzeichnis enthalten sind, können als Vorlage verwendet werden. Weitere können und sollen hinzugefügt werden. ||
| content/02_textteil/einleitung.tex| Beispielkapitel | ja |
| content/02_textteil/kapitel1.tex | Beispielkapitel. Mit vielen nützlichen Tipps und Beispielen. | ja (kann ersetzt / gelöscht werden) |
| content/03_nachspann | Nachspann | |
| content/03_nachspann/anhang.tex  | Analog dem Haupttexteil, aber für den Anhang. | ja |
| content/03_nachspann/eiderklaerung.tex | Die Eiderklärung. Datum und Ort sind anzupassen. | ja |
| content/03_nachspann/hilfsmittelverzeichnis.tex | Tabelle mit den verwendeten Hilfsmitteln | ja |
| latexmkrc| Einstellungen für den Compiler| nein|
| LICENSE| Lizenzvereinbarung. Die Vorlage ist [Urheberechtsfrei](https://creativecommons.org/publicdomain/zero/1.0/deed.de). Kann gelöscht werden. | nein |
| main.tex | Das Hauptdokument, in welchem alle Dateien zusammengeführt werden. | manchmal |
| README.md | Dieses Dokument, kann gelöscht werden. | nein |