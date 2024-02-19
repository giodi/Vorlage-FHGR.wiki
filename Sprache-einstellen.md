Wenn die Arbeit nicht in der deutschen Sprache verfasst wird, müssen einige Dateien angepasst werden, damit die Silbentrennung etc. funktioniert. Das folgende Beispiel zeigt Anpassungen, um die Dokumentsprache auf Englisch zu ändern.

## In preamble.tex
### babel
```latex
\usepackage[english, nswissgerman]{babel}
```
zu

```latex
\usepackage[english]{babel}
```
### Beschriftungen Abbildung
```latex
\DeclareCaptionLabelFormat{figTitle}{%
    Abbildung \the\numexpr\value{figure}+1\relax\\
}
```
zu
```latex
\DeclareCaptionLabelFormat{figTitle}{%
    Figure \the\numexpr\value{figure}+1\relax\\
}
```
### Beschriftungen Tabellen
```latex
\DeclareCaptionLabelFormat{tabTitle}{%
    Tabelle \the\numexpr\value{table}+1\relax \\
} 
```
zu
```latex
\DeclareCaptionLabelFormat{tabTitle}{%
    Table \the\numexpr\value{table}+1\relax \\
} 
```
### Beschriftungen Anmerkung
```latex
\newcommand{\note}[1]{%
    \raggedright\footnotesize{\textit{Anmerkung:} #1}
}%
```
zu
```latex
\newcommand{\note}[1]{%
    \raggedright\footnotesize{\textit{Note:} #1}
}%
```

## In main.tex
```latex
\renewcommand{\contentsname}{Inhaltsverzeichnis}
\renewcommand{\listfigurename}{Abbildungsverzeichnis}
\renewcommand{\listtablename}{Tabellenverzeichnis}
\renewcommand{\acronymname}{Abkürzungsverzeichnis}
```
löschen.

## In metadata.tex
```latex
\newcommand{\sprache}{de}
```
zu
```latex
\newcommand{\sprache}{en}
```

## In Overleaf

| Schritt | Beschreibung                   | Bild                                                                                            |
| ------- | ------------------------------ | ----------------------------------------------------------------------------------------------- |
| 1       | Auf die Schaltfläche **Menu** klicken | ![overleaf-menu](https://github.com/giodi/Vorlage-FHGR/assets/7964115/9fc58246-4275-4c28-aa6f-46cce04c3b9e) |
| 2       | Die Spracheinstellung wechseln | ![overleaf-language](https://github.com/giodi/Vorlage-FHGR/assets/7964115/0b07e5d4-aefb-4c25-bc39-3479bd144be9)|
