# 2627-3ahitm-sew-exercises

My SEW (Software Development) exercises in Java from class 3AHITM, school year 2026/27.

## Structure

Every exercise has its own folder:

```
0X-exercise/
├── assignment/      Assignment (PDF) + unit-tests.zip (the tests for the assignment)
├── data/            CSV files the exercise reads
└── solution.zip     My complete solution (src + test + data)
```

| # | Exercise | Assignment |
|---|----------|------------|
| 01 | [Hashed Zoo](01-hashed-zoo) | AssignmentHashedZoo.pdf |
| 02 | [Billa++ / Billa+++](02-billa-plus-plus) | AssignmentBillaPlusPlus.pdf, AssignmentBillaPlusPlusPlus.pdf |
| 03 | [School Library](03-school-library) | ExamSchoolLibrary.pdf, class-diagram.png |
| 04 | [News Agency](04-news-agency) | unit tests only (no PDF) |
| 05 | [Facility Management](05-facility-management) | AssignmentFacilityManagement.pdf |
| 06 | [Sports Events](06-sports-events) | AssignmentSportsEvents.pdf |

## Try it yourself

1. Read the assignment in `assignment/`
2. Unzip `assignment/unit-tests.zip` and make the tests pass

## View the solution

1. Download and unzip `solution.zip`
2. Open the unzipped folder in **IntelliJ IDEA**
3. Mark `src` as Sources Root and `test` as Test Sources Root, add JUnit 5
4. Run the tests (working directory = project folder, so `data/...` is found)

> The solutions are zipped so GitHub does not count this repo as a pure Java project.
