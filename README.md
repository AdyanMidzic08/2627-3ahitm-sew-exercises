# 2627-3ahitm-sew-exercises

My SEW (Software Development) exercises in Java from class 3AHITM, school year 2026/27.

## Structure

```
assignments/     Assignment PDFs, one folder per exercise
data/            CSV files the exercises read, one folder per exercise
logs/            Log output of the School Library exercise
src/htl/         My solutions (Java), one package per exercise
unit-tests.zip   All unit tests (JUnit 5), unzip to get the test/ folder
```

| # | Exercise | Package | Assignment |
|---|----------|---------|------------|
| 01 | Hashed Zoo | `htl.HashedZoo` | AssignmentHashedZoo.pdf |
| 02 | Billa++ / Billa+++ | `htl.Billa` | AssignmentBillaPlusPlus.pdf, AssignmentBillaPlusPlusPlus.pdf |
| 03 | School Library | `htl.library` | ExamSchoolLibrary.pdf, class-diagram.png |
| 04 | News Agency | `htl.news` | unit tests only (no PDF) |
| 05 | Facility Management | `htl.facilitymgt` | AssignmentFacilityManagement.pdf |
| 06 | Sports Events | `htl.sports` | AssignmentSportsEvents.pdf |

## Run the tests

1. Clone the repo and unzip `unit-tests.zip` in the project root (creates `test/`)
2. Open the project in **IntelliJ IDEA**
3. Mark `src` as Sources Root and `test` as Test Sources Root, add JUnit 5
4. Run the tests with the project root as working directory, so `data/...` is found

> The unit tests are zipped so GitHub does not count this repo as a pure Java project.
