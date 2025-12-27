# Liederbuchv2 Template

## Einleitung

Dieses Template ist im Rahmen der Jugendarbeit des Arbeitskreises Roverstufe des Diözesanverband Freiburg der Deutschen Pfadfinderschaft Sankt Georg entstanden und ist eine Überarbeitung von der zufort veröffentlichten [V1](https://github.com/bockstaller/Liederbuch).

## Änderungen

* **A5 und A6 Support** Die selben Dateien können jetzt verwendet werden um Liederbücher im Format A5 und A6 zu setzten. 
* **Refrain/Bridge/Part/...** Namen für einzelne Sektionen in einem Lied können frei vergeben werden.
* **Kuratenverzeichnis** Das Kuratenverzeichnis wurde mangels nutzen entfernt.

Der Support von A5 und A6 hat ein paar Änderungen an den Layout Befehlen benötigt die inkompatibel zu bislang gesetzten Lieddateien sind.

## Projektaufbau

### main.tex

Die Hauptdatei. Hier wird das Layout festgelegt, benutzerdefinierte Befehle angelegt, die Struktur des Liederbuches definiert, Lieder eingebunden, ...

### images/...

Hier werden alle Bilder und grafischen Gestaltungselemente die in Liedern verwendet werden abgelegt.
Enthält auch kleine Icons die im Layout verwendet werden.
Einen Schwung Illustrationen haben wir hier schon abgespeichert. Bitte beachte die dort abgelegte LICENSE.md Datei wenn du sie verwenden möchtest.

### songs/...

Alle Lieder die im Liederbuch verwendet werden, werden hier gespeichert.

## Format umstellen (A5/A6)

Das Template unterstützt beide Formate A5 und A6. 
Die Umstellung erfolgt in der Datei `main.tex` (Zeilen 1-7):

### A5 Format (Hochformat)

```tex
\newif\iflargevar

% Comment out \largevartrue to set the songbook in A5 or \largevarfalse to set the songbook in A6
%A5
\largevartrue
%A6
% \largevarfalse
```

Für A5 muss `\largevartrue` aktiviert und `\largevarfalse` auskommentiert sein.

### A6 Format (Querformat)

```tex
\newif\iflargevar

% Comment out \largevartrue to set the songbook in A5 or \largevarfalse to set the songbook in A6
%A5
% \largevartrue
%A6
\largevarfalse
```

Für A6 muss `\largevarfalse` aktiviert und `\largevartrue` auskommentiert sein.

Manche Aspekte des Layouts, wie z.B. die Einbettung von Bildern, sollen sich je nach Format unterscheiden.
Dafür kann das `\iflargevar` Konstrukt genutzt werden. 
Ein Verwendungsbeispiel dafür ist am Ende des Readme gelistet.

```tex
\iflargevar
  %A5
   
\else
  %A6
 
\fi
``` 

### Technische Details

Die Formatumstellung bewirkt:

* **A5:** Hochformat (21 cm × 14,8 cm), horizontale Ausrichtung
* **A6:** Querformat (14,8 cm × 10,5 cm), Landscape-Ausrichtung

Die entsprechenden Layout-Definitionen befinden sich in:
* `a5.tex` - Seitenlayout und Typografie für A5
* `a6.tex` - Seitenlayout und Typografie für A6

Nach der Umstellung muss das Dokument neu kompiliert werden.

## Lieder anlegen

Eine Lieddatei beginnt immer mit folgenden Header:

```tex
\def\Titel{Bella Buko}
\def\Interpret{Dirty Dan \& Die Roveresso Boys}
\def\Referenz{Buko 2026}
\def\Capo{}
\LiedSetup
```

* Der Parameter `\Titel` wird als Überschrift des Liedes verwendet, taucht in den Verzeichnissen auf und wird in der Kopfzeile auf der Blattaußenseite verwendet.
* Der Parameter `\Interpret` wird in der Kopfzeile auf der Falzseite verwendet.
* Der Parameter `\Referenz` wird in der Fußzeile auf der Falzseite verwendet und soll auf das Vorkommen dieses Liedes in anderen populären Liederbüchern verweisen.
* Der Parameter `\Capo` (optional) wird neben dem Titel angezeigt, z.B. `\def\Capo{Capo 2}`.
* Der Befehl `\LiedSetup` (ohne Klammern) verwendet die vorherigen Parameter und stellt das richtige Layout sicher.

### Strophen und Parts

Nach dem Header kann das Lied mit verschiedenen Umgebungen strukturiert werden:

#### Verse (Strophe)

Strophen werden automatisch nummeriert:

```tex
\begin{Verse}
    Es kommen [C]Rover [G] \quad von [Dm]Süd bis Nord, [F]\\
    zur [C]Bella Buko [G] \quad an diesem [Am]schönen Ort! [F]\\
    Der [C]Rover-[G]AK aus [Dm]Freiburg ist [F]da.\\
    (Er sagt) „[C]Mi chiamo Rover[G]esso" – und sie ver[Am]liern den Ver[F]stand!
\end{Verse}
```

* Eine Zeile wird mit einem `\\` beendet.
* Gitarrenakkorde werden in eckigen Klammern gesetzt, z.B. `[C]`, `[Am]`, `[G7]`.

#### Part (Refrain, Bridge, etc.)

Für benannte Teile eines Liedes wie Refrain, Bridge, Pre-Chorus, Chorus, Intro, Outro, etc.:

```tex
\begin{Part}[Chorus]
    [C]Bella [G]Buko – [Dm]rot wie die [F]Liebe\\
    [C]La la la [G]la, la la la [Am]la! [F]\qquad
\end{Part}
```

* Der optionale Parameter (z.B. `[Chorus]`, `[Bridge]`, `[Intro]`) definiert den Namen des Parts.
* Wird kein Name angegeben, wird automatisch "Refrain:" verwendet: `\begin{Part}`.

#### Weitere Umgebungen

**Interlude (Zwischenspiel):**

```tex
\begin{Interlude}
    C \quad G \quad Dm \quad F
\end{Interlude}
```

Oder mit eigenem Namen:

```tex
\begin{Interlude}[2x Zwischenspiel]
    E\quad H\quad E\quad A
\end{Interlude}
```

**Accord (Akkordfolgen):**

Für reine Akkordfolgen ohne Text:

```tex
\begin{accord}
    C \quad G \quad Dm \quad F \quad | \quad C \quad G \quad Am \quad F
\end{accord}
```

**Custom (Benutzerdefiniert):**

Für eigene benutzerdefinierte Abschnitte:

```tex
\begin{Custom}[Solo]
    Eigener Text oder Anweisungen
\end{Custom}
```

### Formatierungsbefehle

#### Abstände und Leerzeichen

* `\quad` - Erzeugt einen mittleren horizontalen Abstand (z.B. zwischen Akkorden)
* `\qquad` - Erzeugt einen größeren horizontalen Abstand (doppelt so groß wie `\quad`)
* `\\` - Erzeugt einen Zeilenumbruch

```tex
[C]Text [G]\quad etwas [Am]Abstand [F]\qquad größerer Abstand\\
Neue Zeile
```

#### Textformatierung

* `\textit{...}` - Kursiver Text (z.B. für Anmerkungen oder Hintergrundgesang)
* `\textbf{...}` - Fetter Text (z.B. für Überschriften wie "Bridge:", "Zwischenspiel:")

```tex
Es kommen [C]Rover \textit{(Süd bis Nord)}\\
\textbf{2x Zwischenspiel:}
```

#### Wiederholungszeichen

* `\whzl{}` - Wiederholungszeichen links (öffnend) `|:`
* `\whzr{}` - Wiederholungszeichen rechts (schließend) `:|`

Diese Zeichen werden verwendet, um Wiederholungen zu markieren:

```tex
\whzl{} [Em]Alle, die [H7]mit uns auf [Em]Kaperfahrt fahren \whzr{}
```

### Optionale Teile (OptionalPart)

Für Abschnitte, die je nach Format (A5/A6) unterschiedlich dargestellt werden sollen:

```tex
\begin{OptionalPart}{}
    Und [A]draußen vor der [C]großen Stadt\\
    steh'n die [Hm]Nutten sich die [E]Füße platt.
\end{OptionalPart}
```

* In A5: Wird normal angezeigt mit "Refrain:" als Label
* In A6: Wird nur als Überschrift ohne vollständigen Text angezeigt (platzsparend)
* Optionaler Parameter für eigenen Namen: `\begin{OptionalPart}[Bridge]`

### Bilder einfügen

Bilder können formatabhängig eingebunden werden:

```tex
\iflargevar
  %A5
  % Optional: Spezielle Grafik oder Formatierung für A5
\else
  %A6
  \begin{picture}(50,50)
    \put(70,-120){\hbox{\includegraphics[scale=0.13, angle=0]{images/Pfadigruss.png}}}
  \end{picture}
\fi
```

* `\iflargevar` prüft, ob A5-Format aktiv ist
* Der `\else`-Block wird für A6-Format verwendet
* Mit `\put(x,y)` wird die Position des Bildes festgelegt
* `scale` bestimmt die Größe, `angle` die Rotation

### Lied beenden

Jedes Lied muss mit dem `\LiedEnd`-Befehl beendet werden:

```tex
\LiedEnd
```

### Seitenumbruch

Der Befehl `\liedweiter{}` sorgt dafür, dass ein "Lied geht auf der nächsten Seite weiter"-Zeichen eingefügt wird und eine neue Seite angefangen wird:

```tex
\begin{Verse}
    Erste Strophe...
\end{Verse}

\liedweiter{}

\begin{Verse}
    Zweite Strophe auf neuer Seite...
\end{Verse}
```

### Vollständiges Beispiel

```tex
\def\Titel{Bella Buko}
\def\Interpret{Dirty Dan \& Die Roveresso Boys}
\def\Referenz{Buko 2026}
\def\Capo{}
\LiedSetup

\begin{Part}[Intro]
  \begin{accord}
    C \quad G \quad Dm \quad F
  \end{accord}
\end{Part}

\begin{Verse}
    Es kommen [C]Rover [G] \quad von [Dm]Süd bis Nord, [F]\\
    zur [C]Bella Buko [G] \quad an diesem [Am]schönen Ort! [F]
\end{Verse}

\begin{Part}[Chorus]
    [C]Bella [G]Buko – [Dm]rot wie die [F]Liebe\\
    [C]La la la [G]la, la la la [Am]la! [F]\qquad
\end{Part}

\LiedEnd


```