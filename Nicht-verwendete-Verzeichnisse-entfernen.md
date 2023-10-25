Soll ein Verzeichnis (z. B. Abbildungsverzeichnis, Tabellenverzeichnis, Abkürzungsverzeichnis oder Programmcodeverzeichnis) nicht erscheinen, können die folgenden Zeilen aus der `main.tex` auskommentiert (mittels `%`) werden:

## Für Tabellenverzeichnis
```latex
% List of figures
% \cleardoublepage
% \phantomsection
% \addcontentsline{toc}{chapter}{\listfigurename}
  \pagenumbering{arabic} % Begin arabic pagenumbering % Diese Zeile nicht auskommentieren!
% \listoffigures
```

## Für Tabellenverzeichnis
```latex
% List of tables
% \cleardoublepage
% \phantomsection
% \addcontentsline{toc}{chapter}{\listtablename}
% \listoftables
```

## Für Abkürzungsverzeichnis
```latex
% List of acronyms
% \printglossary[type=\acronymtype]
```

## Für Abkürzungsverzeichnis
```latex
% List of acronyms
% \printglossary[type=\acronymtype]
```

## Für Programmcodeverzeichnis
```latex
% List of code
% \cleardoublepage
% \phantomsection
% \addcontentsline{toc}{chapter}{\lstlistlistingname}
% \lstlistoflistings
```