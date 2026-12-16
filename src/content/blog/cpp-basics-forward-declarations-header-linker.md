---
title: "C++ Basics: Forward Declarations, Header und warum „undefined reference“ vom Linker kommt"
description: "Ein Prototyp verspricht eine Funktion, der Compiler glaubt dir – und der Linker prüft, ob du das Versprechen gehalten hast. Der Unterschied zwischen 'was not declared in this scope' und 'undefined reference', gemessen mit GCC 14."
pubDate: 2026-12-16
series: "C++ Basics"
tags: ["c++", "learncpp", "basics", "python", "tdd"]
draft: true
---

Teil der Serie „C++ Basics" – ich arbeite mich als Python-Entwickler durch learncpp.com (Kapitel 2.7–2.12: Forward Declarations, mehrere Dateien, Präprozessor, Header). Vorheriger Beitrag: [Undefined Behavior](/blog/cpp-basics-undefined-behavior/).

## Das Problem

```cpp
#include <iostream>

int main()
{
    std::cout << "3 + 4 = " << add(3, 4) << '\n';
    return 0;
}

int add(int x, int y)
{
    return x + y;
}
```

Die Funktion ist doch da – zwei Zeilen weiter unten. GCC 14 hält trotzdem beim ersten Blick an:

```text
error: 'add' was not declared in this scope
```

Der Compiler liest von oben nach unten und hat bei Zeile 5 noch nie von `add` gehört. In Python wäre das ein `NameError` zur Laufzeit; in C++ ist es ein Compile-Fehler, bevor das Programm jemals startet.

## Die Lösung: der Prototyp

```cpp
int add(int x, int y); // forward declaration

int main()
{
    std::cout << "3 + 4 = " << add(3, 4) << '\n';
    return 0;
}

int add(int x, int y)
{
    return x + y;
}
```

Ein Prototyp besteht aus Rückgabetyp, Namen, Parametertypen und einem Semikolon – kein Funktionskörper. Er ist ein Versprechen an den Compiler: „Diese Funktion existiert irgendwo, so sieht sie aus." Kompiliert, läuft, `3 + 4 = 7`.

## Die überraschendere Frage: Was passiert ohne Definition?

Jetzt der interessante Teil. Prototyp da, Definition komplett gelöscht – was passiert? Der Compiler beschwert sich nicht. Der Linker tut es:

```text
/usr/bin/ld: ...: undefined reference to `add(int, int)'
collect2: error: ld returned 1 exit status
```

Das ist die Erkenntnis dieses Kapitels: **Build und Link sind zwei getrennte Phasen mit getrennten Jobs.**

| Meldung | Phase | Frage, die gestellt wird |
|---|---|---|
| `'add' was not declared in this scope` | Compiler | Kennt *diese eine Datei* den Namen und seinen Typ? |
| `undefined reference to add(int, int)` | Linker | Gibt es *in irgendeiner Datei* genau eine Definition dazu? |

Der Compiler prüft jede `.cpp`-Datei einzeln (und vergisst dabei alles andere). Der Linker verbindet danach alle Objekt-Dateien und prüft, dass jedes Versprechen eingelöst wurde. Zwei Phasen, zwei Fehlerklassen – und die Reihenfolge, in der man sie sieht, ist ein Debugging-Wegweiser: erst wenn die Compiler-Phase still ist, sagt der Linker überhaupt etwas.

## Mehrere Dateien: der Compiler sieht immer nur eine

Gleiche Situation, aufgeteilt auf `main.cpp` und `add.cpp`:

```cpp
// add.cpp
int add(int x, int y)
{
    return x + y;
}
```

Ohne Prototyp in `main.cpp`: derselbe Compiler-Fehler wie oben – der Compiler weiß nichts von `add.cpp`. Mit Prototyp, aber `add.cpp` nicht mitgelinkt: `undefined reference`. Mit beidem:

```text
g++ -std=c++20 -Wall -Wextra main.cpp add.cpp -o main && ./main
3 + 4 = 7
```

Dabei gilt eine Regel, die sich direkt nachmessen lässt: **Eine Deklaration darf beliebig oft vorkommen, eine Definition genau einmal** (One-Definition-Rule). Ein doppelter Prototyp in derselben Datei kompiliert bei mir sauber mit Exit-Code 0 – Redeklarationen sind legal.

## Header: Prototypen nicht kopieren, inkludieren

Wenn `add()` in fünf Dateien benutzt wird, will niemand fünf Prototypen pflegen. Die Lösung ist eine Header-Datei:

```cpp
// add.h
#ifndef ADD_H
#define ADD_H

int add(int x, int y); // Prototyp: Name, Rueckgabetyp, Parametertypen

#endif // ADD_H
```

`#include` ist reine Textersetzung: Der Präprozessor kopiert den Inhalt der Datei an die Stelle der Direktive. Mit `g++ -E main.cpp` kann man sich das Ergebnis direkt ansehen – der eigene Code, expandiert zu einer einzigen Datei.

Beim Testen hatte ich eine Überraschung: Ein Header mit *nur* einer Deklaration, doppelt inkludiert, kompiliert fehlerfrei – klar, Redeklarationen sind ja legal. Guards werden erst wichtig, sobald **Definitionen** im Header stehen:

```cpp
// point.h OHNE Guard
struct Point {
    double x{0.0};
    double y{0.0};
};
```

```text
error: redefinition of 'struct Point'
note: previous definition of 'struct Point'
```

Mit Guard läuft es, weil die zweite Inklusion leer expandiert. Moderne Alternative: `#pragma once` – nicht im Standard, aber von jedem relevanten Compiler implementiert.

Drei Regeln für Header (aus learncpp, und weil sie weh tun, wenn man sie bricht):

- Header nie mit `using`-Direktiven versehen – jeder Includierende erbt sie sonst.
- Prototyp in den Header, Definition in die `.cpp` – nie umgekehrt.
- Jede Datei inkludiert, was sie selbst benutzt (`main.cpp` braucht `add.h`, nicht die Transitive-Hoffnung über andere Header).

## Mini-Übung (TDD-Stil)

1. **Rot:** Schreibe `main()` mit `add(3, 4)` und die Funktion *darunter*. Kompiliere mit `g++ -std=c++20 -Wall -Wextra -Werror` und lies die Meldung.
2. **Grün:** Prototyp davor. Läuft.
3. **Rot:** Definition löschen, Link-Fehler provozieren – `undefined reference`, Phase zwei.
4. **Rot:** `struct` ohne Guard in einen Header, doppelt inkludieren.
5. **Grün:** Guard setzen (`#ifndef`/`#define`/`#endif` oder `#pragma once`).
6. **Refactor:** `g++ -E main.cpp` – den expandierten Code ansehen und die eigene Include-Kette verstehen.

Der nächste Beitrag der Serie erscheint im neuen Quartal – das Thema steht noch nicht fest. Bis dahin: Declarations sind Versprechen, Definitions sind Wahrheit, und der Linker ist der eine, der nachrechnet.
