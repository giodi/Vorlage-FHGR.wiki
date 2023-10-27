Folgende Anpassungen zeigen, wie vorzugehen ist, wenn mehrere Autor:innen vorhanden sind.

## config/metadata.tex
```latex
\newcommand{\haupttitel}{Titel der Studienarbeit}
\newcommand{\untertitel}{Untertitel}
\newcommand{\zusammenfassung}{Abstract \/ Subject}
\newcommand{\autorenschaft}{Max Mustermann, Nora Neumann}
\newcommand{\studiengang}{BSc Information Science}
\newcommand{\matrikelnummer}{00-000-000}
\newcommand{\adresse}{Musterstrasse 1, Neustrasse 2}
\newcommand{\ort}{Musterhausen, Neuhausen}
\newcommand{\plz}{0000,1111}
\newcommand{\modul}{WIAGRU}
\newcommand{\email}{max.mustermann@stud.fhgr.ch,nora.neumann@stud.fhgr.ch}
\newcommand{\refe}{Prof. Dr. Eva Mustermann}
\newcommand{\coRefe}{Julian Junke}
\newcommand{\abgabedatum}{TT.MM.YYYY}
\newcommand{\abgabedatumRFC}{YYYY-MM-TT}
\newcommand{\sprache}{de}
\newcommand{\schlagworte}{Keyword 1, Keyword 2}
```

## content/01_vorspann/01.1_titelblatt.tex
```latex
\begin{titlepage}
    
    \begin{center}
        Fachhochschule Graubünden, [Institutsname] \\
        \vspace{30mm}
        \huge\textbf{\haupttitel}\\
        \hfill \break
        \large{(\untertitel)}
    \end{center}
    
    \vfill
    
    \begin{flushleft}
    Name: Max Mustermann\\
    Studiengang: BSc Information Science\\
    Matrikelnr.: 00-000-000\\
    Adresse: Musterstrasse 1, 0000~Musterhausen\\
    E-Mail: max.mustermann@stud.fhgr.ch\\
    ~\\
    Name: \autorenschaft\\
    Studiengang: BSc Information Science\\
    Matrikelnr.: 00-000-001\\
    Adresse: Neustrasse 2, 1111~Neuhausen\\
    E-Mail: nora.neumann@stud.fhgr.ch\\
    ~\\
    Modul: \modul\\
    Referent/in: \refe\\
    Koreferent/in: \coRefe\\
    ~\\
    Abgabedatum: \abgabedatum
    \end{flushleft}
    
    \vspace{20mm}
    
\end{titlepage}
```
## content/03_nachspann/eiderklaerung.tex
```latex
\thispagestyle{empty}
\noindent
Ich erkläre hiermit, dass ich diese Arbeit selbstständig verfasst und keine anderen als die angegebenen Quellen und erlaubten Hilfsmittel benutzt habe, einschliesslich der Verwendung von KI-Systemen. Alle Stellen, die wörtlich oder sinngemäss aus Quellen entnommen worden sind, habe ich als solche gekennzeichnet. Ich bin den Vorgaben des Leitfadens wissenschaftliches Arbeiten gefolgt. Mir ist bekannt, dass andernfalls die Hochschulleitung zum Entzug der aufgrund meiner Arbeit verliehenen Qualifikation oder des für meine Arbeit verliehenen Titels berechtigt ist\\
\\
Bern, 13.06.2003 \hfill \includegraphics[width=2cm]{content/00_assets/unterschrift.png}\\
Ort, Datum \hfill Unterschrift Max Mustermann
\\
Bern, 13.06.2003 \hfill \includegraphics[width=2cm]{content/00_assets/unterschrift.png}\\
Ort, Datum \hfill Unterschrift Nora Neuhaus
```

