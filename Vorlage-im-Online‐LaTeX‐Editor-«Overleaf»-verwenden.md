## Projekt kopieren

| Schritt | Beschreibung | Bild |
| ------- | ------------ | ---- |
| 1       | Bei Overleaf [anmelden](https://www.overleaf.com/login). Falls noch kein Account vorhanden, kann [hier](https://www.overleaf.com/register) einer erstellt werden.| |
| 2       | Die Vorlage über diesen [Link](https://www.overleaf.com/read/vcyttfbpdhwp) auf Overleaf öffnen.                                                 |![overleaf](https://github.com/giodi/Vorlage-FHGR/assets/7964115/d655acf2-c026-44df-93d9-1fcfed1f1121)|
| 3       | Auf die Schaltfläche **"Menu"** klicken.                                                                                                                                               | ![Screenshot Schaltfläche Menu](https://github.com/giodi/Vorlage-FHGR/assets/7964115/2578cd3a-7d0c-45fa-939b-a6c20a3e442f)|
| 4       | In der Sidebar auf die Schaltfläche **"Copy Project"** klicken.                                                                                                                   |![overleaf-copy-project](https://github.com/giodi/Vorlage-FHGR/assets/7964115/ed747bba-bcaa-4720-83fe-6757fbe2b1c0)|
| 5       | Im Textfeld **"New Name"** eine gewünschte Bezeichnung eingeben und anschliessend mit Klicken auf die Schaltfläche **"Copy"** bestätigen. Nach einer kurzen Weile lädt das Projekt und es kann mit dem Schreiben begonnen werden.                                                |![overleaf-copy-project-dialog](https://github.com/giodi/Vorlage-FHGR/assets/7964115/337dd8bf-89ba-4d51-81a4-7253f9782f80)|

## Einstellungen überprüfen
| Schritt | Beschreibung | Bild |
| ------- | ------------ | ---- |
| 1       | Auf die Schaltfläche **"Menu"** klicken.                                                                                                                                               | ![Screenshot Schaltfläche Menu](https://github.com/giodi/Vorlage-FHGR/assets/7964115/2578cd3a-7d0c-45fa-939b-a6c20a3e442f)|
| 2       | In der Sidebar prüfen, dass im Abschnitt **"Settings"** die folgenden Einstellungen vorgenommen sind: Compiler (LuaLaTeX), TeX Live Version (2023), Main document (main.tex).|![Screenshot Abschnitt "Settings".](https://github.com/giodi/Vorlage-FHGR/assets/7964115/7707b747-a49c-457a-952f-555e94148aef)|

## Schreibarbeit beginnen
Nun kann mit der Schreibarbeit begonnen werden. Wenn eine neue Datei erstellt wird, kann diese in der `main.tex` Datei bei den folgenden Zeilen ergänzt werden:

```latex
% Start Textteil
\include{content/02_textteil/einleitung}
\include{content/02_textteil/kapitel1}
% Ende Textteil
```