# 2627-3ahitm-sew-uebungen

Meine SEW-Übungen (Java) aus der 3AHITM, Schuljahr 2026/27.

## Aufbau

Jede Übung hat ihren eigenen Ordner:

```
0X-uebung/
├── angabe/          Angabe (PDF) + unit-tests.zip (die Tests zur Angabe)
├── data/            CSV-Dateien, die die Übung einliest
└── loesung.zip      Meine komplette Lösung (src + test + data)
```

| # | Übung | Angabe |
|---|-------|--------|
| 01 | [Hashed Zoo](01-hashed-zoo) | AssignmentHashedZoo.pdf |
| 02 | [Billa++ / Billa+++](02-billa-plus-plus) | AssignmentBillaPlusPlus.pdf, AssignmentBillaPlusPlusPlus.pdf |
| 03 | [School Library](03-school-library) | ExamSchoolLibrary.pdf, klassendiagramm.png |
| 04 | [News Agency](04-news-agency) | nur Unit-Tests (kein PDF) |
| 05 | [Facility Management](05-facility-management) | AssignmentFacilityManagement.pdf |
| 06 | [Sports Events](06-sports-events) | AssignmentSportsEvents.pdf |

## Selbst probieren

1. Angabe in `angabe/` lesen
2. `angabe/unit-tests.zip` entpacken und die Tests grün bekommen

## Lösung anschauen

1. `loesung.zip` herunterladen und entpacken
2. Den entpackten Ordner in **IntelliJ IDEA** öffnen
3. `src` als Sources Root, `test` als Test Sources Root markieren, JUnit 5 hinzufügen
4. Tests ausführen (Working Directory = Projektordner, damit `data/...` gefunden wird)

> Die Lösungen sind gezippt, damit GitHub das Repo nicht als reines Java-Projekt zählt.
