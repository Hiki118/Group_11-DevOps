# Software Engineering Methods

- Master Build Status [![Master Build
  Status](https://github.com/kaungmyatlwin18/Group_11-DevOps/actions/workflows/main.yml/badge.svg?branch=master)](https://github.com/kaungmyatlwin18/Group_11-DevOps/actions/workflows/main.yml)

- Develop Build Status [![Develop Build
  Status](https://github.com/kaungmyatlwin18/Group_11-DevOps/actions/workflows/main.yml/badge.svg?branch=develop)](https://github.com/kaungmyatlwin18/Group_11-DevOps/actions/workflows/main.yml)

- License
  [![LICENSE](https://img.shields.io/github/license/kaungmyatlwin18/Group_11-DevOps.svg?style=flat-square)](https://github.com/kaungmyatlwin18/Group_11-DevOps/blob/master/LICENSE)

- Release
  [![Releases](https://img.shields.io/github/release/kaungmyatlwin18/Group_11-DevOps/all.svg?style=flat-square)](https://github.com/kaungmyatlwin18/Group_11-DevOps/releases)

- Unit Testing [![Unit
  Testing](https://github.com/kaungmyatlwin18/Group_11-DevOps/actions/workflows/unit-tests.yml/badge.svg?branch=develop)](https://github.com/kaungmyatlwin18/Group_11-DevOps/actions/workflows/unit-tests.yml)

- Integration Testing [![Integration
  Testing](https://github.com/kaungmyatlwin18/Group_11-DevOps/actions/workflows/integration-tests.yml/badge.svg?branch=develop)](https://github.com/kaungmyatlwin18/Group_11-DevOps/actions/workflows/integration-tests.yml)

- Develop Code Coverage Workflow [![Develop Code Coverage
  Workflow](https://github.com/kaungmyatlwin18/Group_11-DevOps/actions/workflows/code-coverage.yml/badge.svg?branch=develop)](https://github.com/kaungmyatlwin18/Group_11-DevOps/actions/workflows/code-coverage.yml)

- Master Code Coverage Workflow [![Master Code Coverage
  Workflow](https://github.com/kaungmyatlwin18/Group_11-DevOps/actions/workflows/code-coverage.yml/badge.svg?branch=master)](https://github.com/kaungmyatlwin18/Group_11-DevOps/actions/workflows/code-coverage.yml?query=branch%3Amaster)

The coverage workflow badges show workflow status, not the measured
coverage percentage. Final master verification for v2.0.0 is recorded in
Section 11 and the [published
release](https://github.com/kaungmyatlwin18/Group_11-DevOps/releases/tag/v2.0.0).

# Group 11 — DevOps Project Report

**Module:** SET09803 DevOps

**Project:** Population Reporting System

**Code Review:** 2

**Documentation snapshot:** 2 December 2026 — updated after
documentation PRs
[\#102](https://github.com/kaungmyatlwin18/Group_11-DevOps/pull/102),
[\#104](https://github.com/kaungmyatlwin18/Group_11-DevOps/pull/104) and
[\#105](https://github.com/kaungmyatlwin18/Group_11-DevOps/pull/105).

**Final release:** [Group 11 — Final Release
(v2.0.0)](https://github.com/kaungmyatlwin18/Group_11-DevOps/releases/tag/v2.0.0)
— published on 2 December 2026 (Myanmar time; 1 December 2026 UTC). The annotated `v2.0.0` tag points to
master commit
[c9e1066](https://github.com/kaungmyatlwin18/Group_11-DevOps/commit/c9e10660ca6e77a227e31ea18b88233c7371509b).

**Application verification baseline:** 28 November 2026 (`develop`,
`31d6c65`) — combined application after PRs \#98, \#99 and \#101.
Sections 6 and 9 preserve the test and coverage figures from this
historical development baseline. Final master release verification is
recorded in Section 11.

## 1. Team Members

| Role          | Member          |
|---------------|-----------------|
| Product Owner | Hein Htoo Naing |
| Scrum Master  | Kaung Myat Lwin |
| Developer 1   | Htoo Aung Lin   |
| Developer 2   | Nyan Lin Htet   |
| Developer 3   | Dana Aung       |
| Developer 4   | Thet Aung Hein  |

## 2. Technologies Used

| Technology        | Version / Details                      | Purpose                                            |
|-------------------|----------------------------------------|----------------------------------------------------|
| Java              | JDK 25 (Eclipse Temurin)               | Application development                            |
| Apache Maven      | Maven 3.x                              | Build and test automation                          |
| MySQL             | 8.4                                    | World population database                          |
| MySQL Connector/J | 26.7.0                                 | JDBC connectivity                                  |
| Docker            | Docker Desktop / Docker Compose        | Containerised application and database             |
| JUnit Jupiter     | 5.11.4                                 | Automated tests                                    |
| H2                | 2.3.232                                | In-memory test database                            |
| JaCoCo            | 0.8.16                                 | Code coverage                                      |
| Git and GitHub    | Version control and repository hosting | Issues, branches, pull requests and collaboration  |
| GitHub Actions    | CI workflows                           | Builds, tests, coverage and container verification |
| IntelliJ IDEA     | Java IDE                               | Development and debugging                          |

## 3. Use Case Diagram

<figure>
<img src="docs/use-case-diagram.png" alt="Project use-case overview" />
<figcaption aria-hidden="true">Project use-case overview</figcaption>
</figure>

The console-based Population Reporting System generates reports using
the MySQL World database. Reports cover countries, cities, capitals,
population distribution, selected population totals and language
statistics. Configurable location and Top N parameters support the
relevant reports.

The existing overview diagram and [Sprint 1 detailed use
cases](docs/use-case-diagram.md) are retained. The detailed use cases
cover the six original country reports; their extension to the remaining
features is subject to the team’s documentation review.

### 3.1 How to Run the Application

The full Population Reporting System starts from
`src/main/java/com/napier/sem/App.java`. This class connects to the
MySQL World database and calls
`AutoDisplay.displayAllReports(connection)`. `AutoDisplay.java` runs the
available country, city, capital-city, population and language reports.

**For the complete reporting system, run `App.java`, not `Main.java`.**
`Main.java` is the earlier five-country demonstration and does not run
the complete report suite.

**Requirements**

- Java Development Kit (JDK) 25.
- Apache Maven 3.x.
- Docker Desktop with Docker Compose.
- IntelliJ IDEA (for the IDE method below).

The project includes the MySQL World database setup in `db/` and the
Docker configuration in `docker-compose.yml`.

#### Option 1 — Run `App.java` in IntelliJ IDEA

1.  Open the repository in IntelliJ IDEA.
2.  Allow IntelliJ to import the Maven project and download its
    dependencies.
3.  Set the Project SDK to JDK 25.
4.  Open PowerShell in the repository root and start the MySQL database:

``` powershell
$env:MYSQL_ROOT_PASSWORD = "your_password"
docker compose up -d db
```

5.  In IntelliJ, open **Run → Edit Configurations** and create or select
    an Application configuration for `com.napier.sem.App`.
6.  Set the following environment variables in that run configuration.
    Use the same password entered for `MYSQL_ROOT_PASSWORD`:

``` text
DB_HOST=localhost
DB_PORT=33061
DB_USER=root
DB_PASSWORD=your_password
```

7.  Open `src/main/java/com/napier/sem/App.java` and click the green
    **Run** button.

The application should connect to the World database and display the
available report sections in the IntelliJ Run console.

#### Option 2 — Build and run the packaged JAR

Run these commands from the repository root in Windows PowerShell. The
database password is set before starting MySQL. `DB_PASSWORD` is set
after Maven packaging so the normal Maven build does not unintentionally
enable the optional database integration tests.

``` powershell
$env:MYSQL_ROOT_PASSWORD = "your_password"
docker compose up -d db

mvn -B clean package

$env:DB_HOST = "localhost"
$env:DB_PORT = "33061"
$env:DB_USER = "root"
$env:DB_PASSWORD = $env:MYSQL_ROOT_PASSWORD

java -jar target/DevOps_Group_11-1.0-SNAPSHOT.jar
```

The Maven Shade configuration packages `com.napier.sem.App` as the JAR
entry point.

#### Option 3 — Build and run with Docker

Run these commands from the repository root. The Maven package step must
run first because the Dockerfile copies the packaged JAR from `target/`.

``` powershell
$env:MYSQL_ROOT_PASSWORD = "your_password"

mvn -B clean package
docker compose build app
docker compose up -d db
docker compose run --rm app
```

The Docker application container uses the `db` service as its database
host and receives the password from `MYSQL_ROOT_PASSWORD`.

To stop the database and other Compose services:

``` powershell
docker compose down
```

**Expected output**

A successful run should show:

- `Successfully connected to World database!`
- The available report headings, including the Issue identifiers.
- `AVAILABLE REPORTS COMPLETED`

The full application is expected to execute 32 report sections when the
complete World database schema and all report classes are present.

**Database password:** Replace `your_password` with a password of your
choice. Use the same password for the MySQL container and the Java
application. Do not commit real passwords or credentials to GitHub.

## 4. Results and Outcomes

**32 of 32 functional requirements implemented (100%).** All feature
implementations are merged into `develop`. Final IntelliJ and default
Docker executions produced all 32 expected report sections. This
describes the development verification baseline; the subsequent v2.0.0
master release verification is recorded in Section 11. These checks do
not prove every possible input configuration.

| Category                        | Implemented |  Total |
|---------------------------------|------------:|-------:|
| Country Reports                 |           6 |      6 |
| City Reports                    |          10 |     10 |
| Capital City Reports            |           6 |      6 |
| Population Distribution Reports |           3 |      3 |
| Population Information          |           6 |      6 |
| Language Statistics             |           1 |      1 |
| **Total**                       |      **32** | **32** |

Each row links to its issue, merged PR and actual console screenshot.
Long report screenshots show representative visible rows rather than
every result. Figures are from the supplied World database, not current
demographic estimates. District totals represent recorded city
populations in the selected district.

### 4.1 Country Reports

|  ID | Requirement                                | GitHub Issue                                                       | Pull Request                                                                                                                           | Met? | Output Screenshot                                                                                             |
|----:|--------------------------------------------|--------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------|------|---------------------------------------------------------------------------------------------------------------|
|   1 | All countries in the world by population   | [\#2](https://github.com/kaungmyatlwin18/Group_11-DevOps/issues/2) | [\#37](https://github.com/kaungmyatlwin18/Group_11-DevOps/pull/37)                                                                     | Yes  | [<img src="docs/screenshots/issue-02.png" width="320" alt="Issue 2 output" />](docs/screenshots/issue-02.png) |
|   2 | All countries in a continent by population | [\#4](https://github.com/kaungmyatlwin18/Group_11-DevOps/issues/4) | [\#37](https://github.com/kaungmyatlwin18/Group_11-DevOps/pull/37)                                                                     | Yes  | [<img src="docs/screenshots/issue-04.png" width="320" alt="Issue 4 output" />](docs/screenshots/issue-04.png) |
|   3 | All countries in a region by population    | [\#6](https://github.com/kaungmyatlwin18/Group_11-DevOps/issues/6) | [\#38](https://github.com/kaungmyatlwin18/Group_11-DevOps/pull/38)                                                                     | Yes  | [<img src="docs/screenshots/issue-06.png" width="320" alt="Issue 6 output" />](docs/screenshots/issue-06.png) |
|   4 | Top N countries in the world               | [\#7](https://github.com/kaungmyatlwin18/Group_11-DevOps/issues/7) | [\#41](https://github.com/kaungmyatlwin18/Group_11-DevOps/pull/41)                                                                     | Yes  | [<img src="docs/screenshots/issue-07.png" width="320" alt="Issue 7 output" />](docs/screenshots/issue-07.png) |
|   5 | Top N countries in a continent             | [\#8](https://github.com/kaungmyatlwin18/Group_11-DevOps/issues/8) | [\#40](https://github.com/kaungmyatlwin18/Group_11-DevOps/pull/40), [\#98](https://github.com/kaungmyatlwin18/Group_11-DevOps/pull/98) | Yes  | [<img src="docs/screenshots/issue-08.png" width="320" alt="Issue 8 output" />](docs/screenshots/issue-08.png) |
|   6 | Top N countries in a region                | [\#9](https://github.com/kaungmyatlwin18/Group_11-DevOps/issues/9) | [\#40](https://github.com/kaungmyatlwin18/Group_11-DevOps/pull/40), [\#98](https://github.com/kaungmyatlwin18/Group_11-DevOps/pull/98) | Yes  | [<img src="docs/screenshots/issue-09.png" width="320" alt="Issue 9 output" />](docs/screenshots/issue-09.png) |

### 4.2 City Reports

|  ID | Requirement                             | GitHub Issue                                                         | Pull Request                                                       | Met? | Output Screenshot                                                                                              |
|----:|-----------------------------------------|----------------------------------------------------------------------|--------------------------------------------------------------------|------|----------------------------------------------------------------------------------------------------------------|
|   7 | All cities in the world by population   | [\#10](https://github.com/kaungmyatlwin18/Group_11-DevOps/issues/10) | [\#62](https://github.com/kaungmyatlwin18/Group_11-DevOps/pull/62) | Yes  | [<img src="docs/screenshots/issue-10.png" width="320" alt="Issue 10 output" />](docs/screenshots/issue-10.png) |
|   8 | All cities in a continent by population | [\#11](https://github.com/kaungmyatlwin18/Group_11-DevOps/issues/11) | [\#63](https://github.com/kaungmyatlwin18/Group_11-DevOps/pull/63) | Yes  | [<img src="docs/screenshots/issue-11.png" width="320" alt="Issue 11 output" />](docs/screenshots/issue-11.png) |
|   9 | All cities in a region by population    | [\#12](https://github.com/kaungmyatlwin18/Group_11-DevOps/issues/12) | [\#59](https://github.com/kaungmyatlwin18/Group_11-DevOps/pull/59) | Yes  | [<img src="docs/screenshots/issue-12.png" width="320" alt="Issue 12 output" />](docs/screenshots/issue-12.png) |
|  10 | All cities in a country by population   | [\#13](https://github.com/kaungmyatlwin18/Group_11-DevOps/issues/13) | [\#60](https://github.com/kaungmyatlwin18/Group_11-DevOps/pull/60) | Yes  | [<img src="docs/screenshots/issue-13.png" width="320" alt="Issue 13 output" />](docs/screenshots/issue-13.png) |
|  11 | All cities in a district by population  | [\#14](https://github.com/kaungmyatlwin18/Group_11-DevOps/issues/14) | [\#58](https://github.com/kaungmyatlwin18/Group_11-DevOps/pull/58) | Yes  | [<img src="docs/screenshots/issue-14.png" width="320" alt="Issue 14 output" />](docs/screenshots/issue-14.png) |
|  12 | Top N cities in the world               | [\#15](https://github.com/kaungmyatlwin18/Group_11-DevOps/issues/15) | [\#64](https://github.com/kaungmyatlwin18/Group_11-DevOps/pull/64) | Yes  | [<img src="docs/screenshots/issue-15.png" width="320" alt="Issue 15 output" />](docs/screenshots/issue-15.png) |
|  13 | Top N cities in a continent             | [\#16](https://github.com/kaungmyatlwin18/Group_11-DevOps/issues/16) | [\#65](https://github.com/kaungmyatlwin18/Group_11-DevOps/pull/65) | Yes  | [<img src="docs/screenshots/issue-16.png" width="320" alt="Issue 16 output" />](docs/screenshots/issue-16.png) |
|  14 | Top N cities in a region                | [\#17](https://github.com/kaungmyatlwin18/Group_11-DevOps/issues/17) | [\#66](https://github.com/kaungmyatlwin18/Group_11-DevOps/pull/66) | Yes  | [<img src="docs/screenshots/issue-17.png" width="320" alt="Issue 17 output" />](docs/screenshots/issue-17.png) |
|  15 | Top N cities in a country               | [\#18](https://github.com/kaungmyatlwin18/Group_11-DevOps/issues/18) | [\#67](https://github.com/kaungmyatlwin18/Group_11-DevOps/pull/67) | Yes  | [<img src="docs/screenshots/issue-18.png" width="320" alt="Issue 18 output" />](docs/screenshots/issue-18.png) |
|  16 | Top N cities in a district              | [\#19](https://github.com/kaungmyatlwin18/Group_11-DevOps/issues/19) | [\#68](https://github.com/kaungmyatlwin18/Group_11-DevOps/pull/68) | Yes  | [<img src="docs/screenshots/issue-19.png" width="320" alt="Issue 19 output" />](docs/screenshots/issue-19.png) |

### 4.3 Capital City Reports

|  ID | Requirement                                     | GitHub Issue                                                         | Pull Request                                                       | Met? | Output Screenshot                                                                                              |
|----:|-------------------------------------------------|----------------------------------------------------------------------|--------------------------------------------------------------------|------|----------------------------------------------------------------------------------------------------------------|
|  17 | All capital cities in the world by population   | [\#20](https://github.com/kaungmyatlwin18/Group_11-DevOps/issues/20) | [\#69](https://github.com/kaungmyatlwin18/Group_11-DevOps/pull/69) | Yes  | [<img src="docs/screenshots/issue-20.png" width="320" alt="Issue 20 output" />](docs/screenshots/issue-20.png) |
|  18 | All capital cities in a continent by population | [\#21](https://github.com/kaungmyatlwin18/Group_11-DevOps/issues/21) | [\#70](https://github.com/kaungmyatlwin18/Group_11-DevOps/pull/70) | Yes  | [<img src="docs/screenshots/issue-21.png" width="320" alt="Issue 21 output" />](docs/screenshots/issue-21.png) |
|  19 | All capital cities in a region by population    | [\#22](https://github.com/kaungmyatlwin18/Group_11-DevOps/issues/22) | [\#71](https://github.com/kaungmyatlwin18/Group_11-DevOps/pull/71) | Yes  | [<img src="docs/screenshots/issue-22.png" width="320" alt="Issue 22 output" />](docs/screenshots/issue-22.png) |
|  20 | Top N capital cities in the world               | [\#23](https://github.com/kaungmyatlwin18/Group_11-DevOps/issues/23) | [\#72](https://github.com/kaungmyatlwin18/Group_11-DevOps/pull/72) | Yes  | [<img src="docs/screenshots/issue-23.png" width="320" alt="Issue 23 output" />](docs/screenshots/issue-23.png) |
|  21 | Top N capital cities in a continent             | [\#24](https://github.com/kaungmyatlwin18/Group_11-DevOps/issues/24) | [\#82](https://github.com/kaungmyatlwin18/Group_11-DevOps/pull/82) | Yes  | [<img src="docs/screenshots/issue-24.png" width="320" alt="Issue 24 output" />](docs/screenshots/issue-24.png) |
|  22 | Top N capital cities in a region                | [\#25](https://github.com/kaungmyatlwin18/Group_11-DevOps/issues/25) | [\#83](https://github.com/kaungmyatlwin18/Group_11-DevOps/pull/83) | Yes  | [<img src="docs/screenshots/issue-25.png" width="320" alt="Issue 25 output" />](docs/screenshots/issue-25.png) |

### 4.4 Population Distribution Reports

|  ID | Requirement                                                                          | GitHub Issue                                                         | Pull Request                                                       | Met? | Output Screenshot                                                                                              |
|----:|--------------------------------------------------------------------------------------|----------------------------------------------------------------------|--------------------------------------------------------------------|------|----------------------------------------------------------------------------------------------------------------|
|  23 | Population living and not living in cities for each continent, including percentages | [\#26](https://github.com/kaungmyatlwin18/Group_11-DevOps/issues/26) | [\#73](https://github.com/kaungmyatlwin18/Group_11-DevOps/pull/73) | Yes  | [<img src="docs/screenshots/issue-26.png" width="320" alt="Issue 26 output" />](docs/screenshots/issue-26.png) |
|  24 | Population living and not living in cities for each region, including percentages    | [\#27](https://github.com/kaungmyatlwin18/Group_11-DevOps/issues/27) | [\#74](https://github.com/kaungmyatlwin18/Group_11-DevOps/pull/74) | Yes  | [<img src="docs/screenshots/issue-27.png" width="320" alt="Issue 27 output" />](docs/screenshots/issue-27.png) |
|  25 | Population living and not living in cities for each country, including percentages   | [\#28](https://github.com/kaungmyatlwin18/Group_11-DevOps/issues/28) | [\#75](https://github.com/kaungmyatlwin18/Group_11-DevOps/pull/75) | Yes  | [<img src="docs/screenshots/issue-28.png" width="320" alt="Issue 28 output" />](docs/screenshots/issue-28.png) |

### 4.5 Population Information

|  ID | Requirement                        | GitHub Issue                                                         | Pull Request                                                       | Met? | Output Screenshot                                                                                              |
|----:|------------------------------------|----------------------------------------------------------------------|--------------------------------------------------------------------|------|----------------------------------------------------------------------------------------------------------------|
|  26 | Population of the world            | [\#29](https://github.com/kaungmyatlwin18/Group_11-DevOps/issues/29) | [\#88](https://github.com/kaungmyatlwin18/Group_11-DevOps/pull/88) | Yes  | [<img src="docs/screenshots/issue-29.png" width="320" alt="Issue 29 output" />](docs/screenshots/issue-29.png) |
|  27 | Population of a selected continent | [\#30](https://github.com/kaungmyatlwin18/Group_11-DevOps/issues/30) | [\#89](https://github.com/kaungmyatlwin18/Group_11-DevOps/pull/89) | Yes  | [<img src="docs/screenshots/issue-30.png" width="320" alt="Issue 30 output" />](docs/screenshots/issue-30.png) |
|  28 | Population of a selected region    | [\#31](https://github.com/kaungmyatlwin18/Group_11-DevOps/issues/31) | [\#90](https://github.com/kaungmyatlwin18/Group_11-DevOps/pull/90) | Yes  | [<img src="docs/screenshots/issue-31.png" width="320" alt="Issue 31 output" />](docs/screenshots/issue-31.png) |
|  29 | Population of a selected country   | [\#32](https://github.com/kaungmyatlwin18/Group_11-DevOps/issues/32) | [\#91](https://github.com/kaungmyatlwin18/Group_11-DevOps/pull/91) | Yes  | [<img src="docs/screenshots/issue-32.png" width="320" alt="Issue 32 output" />](docs/screenshots/issue-32.png) |
|  30 | Population of a selected district  | [\#33](https://github.com/kaungmyatlwin18/Group_11-DevOps/issues/33) | [\#86](https://github.com/kaungmyatlwin18/Group_11-DevOps/pull/86) | Yes  | [<img src="docs/screenshots/issue-33.png" width="320" alt="Issue 33 output" />](docs/screenshots/issue-33.png) |
|  31 | Population of a selected city      | [\#34](https://github.com/kaungmyatlwin18/Group_11-DevOps/issues/34) | [\#84](https://github.com/kaungmyatlwin18/Group_11-DevOps/pull/84) | Yes  | [<img src="docs/screenshots/issue-34.png" width="320" alt="Issue 34 output" />](docs/screenshots/issue-34.png) |

### 4.6 Language Statistics

|  ID | Requirement                                                                                                                              | GitHub Issue                                                         | Pull Request                                                       | Met? | Output Screenshot                                                                                              |
|----:|------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------|--------------------------------------------------------------------|------|----------------------------------------------------------------------------------------------------------------|
|  32 | Population speaking Chinese, English, Hindi, Spanish and Arabic, including percentages of world population; sorted by number of speakers | [\#35](https://github.com/kaungmyatlwin18/Group_11-DevOps/issues/35) | [\#85](https://github.com/kaungmyatlwin18/Group_11-DevOps/pull/85) | Yes  | [<img src="docs/screenshots/issue-35.png" width="320" alt="Issue 35 output" />](docs/screenshots/issue-35.png) |

## 5. Completed Feature Evidence

The screenshots in Section 4 demonstrate all 32 report outputs. Issues
\#2, \#4 and \#6 retain their Code Review 1 screenshots; the other
report screenshots are retained from Code Review 2 except Issues \#8 and
\#9, which have been refreshed using the final combined application. All
32 expected requirement screenshot paths exist at the verified baseline.
See the [final verification record](docs/final-evidence/README.md) for
the latest runtime checks and evidence limitations. Full-size evidence
is available in [docs/screenshots](docs/screenshots/).

Since Code Review 1, the team has added the city and capital reports,
population distribution reports, individual population information and
language statistics. Supporting work includes automated unit and
integration testing, JaCoCo coverage and a bug reporting system. Changes
are traceable through the linked feature PRs.

## 6. Testing and Outcome

Verification snapshot: `31d6c65` on `develop`, 28 November 2026.

| Workflow / test scope             | Total tests | Passed | Failures | Errors | Skipped | Status |
|-----------------------------------|------------:|-------:|---------:|-------:|--------:|--------|
| Unit and H2-backed tests          |         445 |    442 |        0 |      0 |       3 | Passed |
| Full suite with MySQL integration |         445 |    445 |        0 |      0 |       0 | Passed |
| JaCoCo coverage                   |         445 |    442 |        0 |      0 |       3 | Passed |
| Maven and Docker CI               |         445 |    442 |        0 |      0 |       3 | Passed |
| Local Maven clean verify          |         445 |    442 |        0 |      0 |       3 | Passed |

The three MySQL integration tests are intentionally skipped when
database credentials are unset. The separate MySQL integration workflow
executed all three successfully. These suites overlap; do not add their
test counts together. The local Maven build completed with
`BUILD SUCCESS` in 10.084 seconds.

| Post-merge GitHub Actions evidence                                                                       | Result  |
|----------------------------------------------------------------------------------------------------------|---------|
| [Unit Testing](https://github.com/kaungmyatlwin18/Group_11-DevOps/actions/runs/46155389733)              | Success |
| [MySQL Integration Testing](https://github.com/kaungmyatlwin18/Group_11-DevOps/actions/runs/46155389834) | Success |
| [Code Coverage](https://github.com/kaungmyatlwin18/Group_11-DevOps/actions/runs/46155389760)             | Success |
| [Maven and Docker CI](https://github.com/kaungmyatlwin18/Group_11-DevOps/actions/runs/46155389736)       | Success |

Supporting PRs: [integration
testing](https://github.com/kaungmyatlwin18/Group_11-DevOps/pull/61),
[unit testing
\#78](https://github.com/kaungmyatlwin18/Group_11-DevOps/pull/78),
[coverage
\#79](https://github.com/kaungmyatlwin18/Group_11-DevOps/pull/79),
[coverage action maintenance
\#87](https://github.com/kaungmyatlwin18/Group_11-DevOps/pull/87),
[runtime Top N
\#98](https://github.com/kaungmyatlwin18/Group_11-DevOps/pull/98),
[master coverage trigger
\#99](https://github.com/kaungmyatlwin18/Group_11-DevOps/pull/99) and
[Docker deployment
\#101](https://github.com/kaungmyatlwin18/Group_11-DevOps/pull/101).

Run unit and H2-backed tests from the repository root in Windows
PowerShell:

``` powershell
Remove-Item Env:DB_PASSWORD -ErrorAction SilentlyContinue
mvn -B clean verify
```

### 6.1 Final execution verification

| Check                                     | Result                                     |
|-------------------------------------------|--------------------------------------------|
| IntelliJ report sections                  | 32/32                                      |
| Issue \#8 runtime input                   | Europe, N = 5                              |
| Issue \#9 runtime input                   | Southeast Asia, N = 2                      |
| Default Docker entry point                | 32 distinct expected report sections       |
| Missing, unexpected or duplicate sections | 0                                          |
| Database connection / completion marker   | Confirmed                                  |
| Database error scan                       | 0 matches                                  |
| Successful local deployment exit code     | 0 (recorded in original terminal output)   |
| Missing credentials test                  | Exit code 1 verified in Issue \#100 and CI |

See the [final verification record](docs/final-evidence/README.md),
[complete Docker
output](docs/final-evidence/group11-final-deployment.txt) and
[deployment summary
screenshot](docs/final-evidence/final-docker-deployment-success.png).
Default Docker uses default report parameters; the custom runtime
configuration was verified separately in IntelliJ. The supplied dataset
warnings and Windows console character-rendering limitation are
disclosed in the verification record.

## 7. Conclusion

At the 28 November development verification baseline, all 32 report
implementations were merged into `develop`, and all 32 report sections
executed in the final local IntelliJ and default Docker runs. All four
post-merge CI workflows passed. The full MySQL integration suite passed
all 445 tests with no skips, failures or errors. The local and coverage
runs passed 442 tests with three intentional skips. Development coverage
is recorded in Section 9. The subsequent v2.0.0 release was promoted to
`master` through PR \#107 on 1 December 2026; final master verification
is summarised in Section 11. Report execution and code coverage do not
establish exhaustive functional correctness.

## 8. Individual Contribution Percentages

| Matric    | Code Review 1 | Code Review 2 |
|-----------|--------------:|--------------:|
| 40841053  |           17% |        16.67% |
| 40841054  |           17% |        16.66% |
| 40841060  |           17% |        16.66% |
| 40841062  |           17% |        16.67% |
| 40841068  |           15% |        16.67% |
| 40840490  |           17% |        16.67% |
| **Total** |      **100%** |      **100%** |

Code Review 1 percentages are retained from the first review. For Code
Review 2, the Product Owner (Hein Htoo Naing) and Scrum Master (Kaung
Myat Lwin) agreed 16.66% each. The four developers (Htoo Aung Lin, Nyan
Lin Htet, Dana Aung and Thet Aung Hein) agreed 16.67% each. All six
members confirmed the allocation, which totals 100%.

The role-based agreement is also summarised below:

| Role          | Member          | Code Review 2 |
|---------------|-----------------|--------------:|
| Product Owner | Hein Htoo Naing |        16.66% |
| Scrum Master  | Kaung Myat Lwin |        16.66% |
| Developer 1   | Htoo Aung Lin   |        16.67% |
| Developer 2   | Nyan Lin Htet   |        16.67% |
| Developer 3   | Dana Aung       |        16.67% |
| Developer 4   | Thet Aung Hein  |        16.67% |
| **Total**     | **Six members** |      **100%** |

## 9. Automated Test Coverage (JaCoCo)

Development snapshot: `31d6c65`, 28 November 2026. JaCoCo measures
production code exercised by unit and H2-backed tests.

| Metric      | Covered | Total | Coverage |
|-------------|--------:|------:|---------:|
| Instruction |   5,527 | 5,754 |   96.05% |
| Line        |   1,172 | 1,231 |   95.21% |
| Branch      |     435 |   528 |   82.39% |
| Method      |     202 |   212 |   95.28% |
| Class       |      69 |    71 |   97.18% |
| Complexity  |     393 |   476 |   82.56% |

The percentages are calculated from the exact missed and total counters
in the local HTML report. Line and branch counts match the [post-merge
GitHub coverage
job](https://github.com/kaungmyatlwin18/Group_11-DevOps/actions/runs/46155389760/job/141010799369).
The HTML report displays whole-number percentages. No application-class
exclusions or minimum coverage threshold are configured. Untested
branches remain, particularly in the core application and population
report packages.

<figure>
<img src="docs/screenshots/jacoco-final-coverage.png"
alt="Final local JaCoCo report" />
<figcaption aria-hidden="true">Final local JaCoCo report</figcaption>
</figure>

### Generate the report locally (Windows PowerShell)

``` powershell
Remove-Item Env:DB_PASSWORD -ErrorAction SilentlyContinue
mvn -B clean verify
Start-Process (Resolve-Path "target/site/jacoco/index.html")
```

The full report is generated under `target/site/jacoco/`, including
`index.html`, `jacoco.xml` and `jacoco.csv`. Generated build output is
not committed to Git. Download the `group11-jacoco-coverage` artifact
from the [successful coverage
run](https://github.com/kaungmyatlwin18/Group_11-DevOps/actions/runs/46155389760),
extract it and open `index.html`. Use missed lines and branches to guide
future tests. Coverage does not replace MySQL integration or Docker
verification. PR \#99 enabled the coverage workflow on pushes to
`master`. The published v2.0.0 release records final master line
coverage of 95.21% and branch coverage of 82.39%; see Section 11.

## 10. GitHub Bug Reporting System

The bug reporting template and resolution documentation were added
through [Issue
\#80](https://github.com/kaungmyatlwin18/Group_11-DevOps/issues/80) and
[PR \#81](https://github.com/kaungmyatlwin18/Group_11-DevOps/pull/81).

- [Bug report template](.github/ISSUE_TEMPLATE/bug_report.md):
  description, reproduction steps, expected and actual behaviour,
  environment, severity and evidence.
- [Bug reporting process](docs/bug-reporting.md): prioritisation,
  assignment, fix branch, regression testing, PR review and closure.

Severity levels are Critical, High, Medium and Low. Only genuine defects
should be recorded as ordinary bugs; controlled fault-injection
exercises must be explicitly labelled as demonstrations. The documented
process uses `fix/issue-N-short-description` branches and reviewed pull
requests targeting `develop`.

### 10.1 Error and Bug Register

The [Error and Bug Register](docs/error-and-bug-log.md) records four
historical development/CI errors, one controlled application-logic
defect demonstration, one genuine historical CI/CD configuration defect
and two genuine defects resolved during final verification. The original
29 historical screenshots are preserved, together with the later BUG-03
and Issue \#100 evidence.

| ID       | Error or bug                                                     | Outcome                                                                                                                                                                                                                     |
|----------|------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ERROR-01 | Docker Hub HTTP 429 rate limit                                   | CI recovered after changing base-image registry                                                                                                                                                                             |
| ERROR-02 | Docker Hub HTTP 504 gateway timeout                              | CI recovered after changing base-image registry                                                                                                                                                                             |
| ERROR-03 | JaCoCo plugin resolution failure                                 | Same workflow rerun successfully; underlying cause unconfirmed                                                                                                                                                              |
| ERROR-04 | Java compilation failure                                         | Later successful build verified; original fix unconfirmed                                                                                                                                                                   |
| BUG-01   | Top N capital cities in a region returns one fewer result        | Controlled defect reproduced locally; regression test merged                                                                                                                                                                |
| BUG-02   | Incorrect unit testing workflow push branch trigger              | Branch filter corrected; PR CI passed and correction merged                                                                                                                                                                 |
| BUG-03   | Fixed runtime location and Top N for country reports \#8 and \#9 | [Issue \#97](https://github.com/kaungmyatlwin18/Group_11-DevOps/issues/97) closed; [PR \#98](https://github.com/kaungmyatlwin18/Group_11-DevOps/pull/98) merged; corrected runtime output verified                          |
| BUG-04   | Docker JAR launched demonstration instead of complete reports    | [Issue \#100](https://github.com/kaungmyatlwin18/Group_11-DevOps/issues/100) closed; [PR \#101](https://github.com/kaungmyatlwin18/Group_11-DevOps/pull/101) merged; default Docker execution and failure handling verified |

### 10.2 Controlled Bug Reporting and Resolution Demonstration

On 26 November 2026, the team demonstrated the bug reporting workflow
using an intentionally introduced off-by-one error on an isolated local
branch. The original shared implementation was correct, and the
defective code was not committed or merged. The controlled exercise is
recorded separately from genuine historical errors.

- **Bug report:** [Issue
  \#94](https://github.com/kaungmyatlwin18/Group_11-DevOps/issues/94),
  related to [Issue
  \#25](https://github.com/kaungmyatlwin18/Group_11-DevOps/issues/25).
- **Developer:** Htoo Aung Lin; **Scrum Master reviewer:** Kaung Myat
  Lwin.
- **Reviewed PR:** [PR
  \#95](https://github.com/kaungmyatlwin18/Group_11-DevOps/pull/95),
  merged into `develop` at
  [`3092ca3`](https://github.com/kaungmyatlwin18/Group_11-DevOps/commit/3092ca3e3a41803dbf16c3aca8eb532106149bee).
- **Result:** All 20 related tests passed; the post-merge MySQL
  integration workflow passed all 434 tests with zero failures, errors
  or skips. All four post-merge CI workflows passed.

| Bug detection                                                                                                                               | Formal review                                                                                                  |
|---------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------|
| [![JUnit detected the controlled defect](docs/bug-evidence/bug-01-junit-test-failure.png)](docs/bug-evidence/bug-01-junit-test-failure.png) | [![Scrum Master approval](docs/bug-evidence/bug-01-pr-approval.png)](docs/bug-evidence/bug-01-pr-approval.png) |

See the [complete resolution evidence and test
results](docs/error-and-bug-log.md#4-bug-01--top-n-capital-cities-report-returns-one-fewer-result)
and [evidence directory](docs/bug-evidence/). These are historical
results from the controlled demonstration; the current combined results
are in Section 6.

### 10.3 Historical CI/CD Configuration Bug

On 19 November 2026, the unit testing workflow’s push branch filter was
corrected from `test/issue-76-unit-tests` to `test/unit-testing`. The
mismatch would prevent pushes to the intended working branch from
triggering that workflow through its push configuration. This was a
genuine historical configuration defect, not a controlled exercise or an
application logic bug.

- **Related issue:** [\#76 — Unit
  testing](https://github.com/kaungmyatlwin18/Group_11-DevOps/issues/76).
- **Correction:** [Commit
  `0788b20`](https://github.com/kaungmyatlwin18/Group_11-DevOps/commit/0788b2004ee69dab9611815bcf52f47bda5fdf38),
  merged through [PR
  \#78](https://github.com/kaungmyatlwin18/Group_11-DevOps/pull/78).
- **Verification:** [Unit testing PR
  workflow](https://github.com/kaungmyatlwin18/Group_11-DevOps/actions/runs/44499559920)
  passed with 283 tests recorded (280 passed, 3 skipped, 0 failures, 0
  errors). This was a pull-request-triggered run, not direct
  verification of the corrected push trigger. These are historical
  results, not the latest test totals.

| Incorrect branch filter                                                                                                              | Corrected branch filter                                                                                             |
|--------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------|
| [![Original workflow configuration](docs/bug-evidence/bug-02-incorrect-trigger.png)](docs/bug-evidence/bug-02-incorrect-trigger.png) | [![Workflow branch correction](docs/bug-evidence/bug-02-trigger-fix.png)](docs/bug-evidence/bug-02-trigger-fix.png) |

See [BUG-02 in the error and bug
register](docs/error-and-bug-log.md#5-bug-02--incorrect-unit-testing-workflow-branch-trigger)
for the full evidence and verification limitations.

### 10.4 Docker deployment entry point - Issue \#100

[Issue
\#100](https://github.com/kaungmyatlwin18/Group_11-DevOps/issues/100)
records a genuine deployment defect: the packaged JAR launched the
five-country demonstration instead of the complete population reporting
application.

The application entry point was corrected, database connection retry
handling was added, and unsuccessful database connections now return a
non-zero exit code.

Historical issue-branch verification results (before the final combined
merge):

- All 32 expected report sections executed using the default Docker
  entry point.
- Six new deployment regression tests passed.
- Maven recorded 440 tests: 437 passed, 3 skipped, 0 failures and 0
  errors.
- Missing database credentials correctly returned exit code 1.
- GitHub Actions successfully verified all 32 distinct report
  identifiers and failure handling.

See the [deployment investigation and verification
record](docs/bug-evidence/issue-100-deployment/README.md) for the
complete implementation details, before-and-after comparison,
screenshots and CI evidence.

[PR \#101](https://github.com/kaungmyatlwin18/Group_11-DevOps/pull/101)
was independently reviewed, approved and merged into `develop` on 28
November 2026 at `31d6c65`. Issue \#100 is closed. All four post-merge
CI workflows passed; the final local default Docker run again executed
32 distinct expected reports. The historical 440-test count above is not
the final combined count.

### 10.5 Runtime Top N configuration — Issue \#97 (BUG-03)

[Issue
\#97](https://github.com/kaungmyatlwin18/Group_11-DevOps/issues/97)
identified fixed continent/region and N values in the report runner for
Issues \#8 and \#9. [PR
\#98](https://github.com/kaungmyatlwin18/Group_11-DevOps/pull/98)
introduced independent runtime parameters, retained default values,
validated N and added five regression tests. The PR was independently
approved and merged into `develop` at `cbc3cca`; Issue \#97 is closed.

The final IntelliJ run confirmed five countries in Europe for \#8 and
two countries in Southeast Asia for \#9. See the [updated Issue \#8
screenshot](docs/screenshots/issue-08.png), [updated Issue \#9
screenshot](docs/screenshots/issue-09.png) and [historical bug
evidence](docs/bug-evidence/bug-03-after-output.png).

PR \#99 separately enabled master coverage workflow execution. It is a
CI configuration enhancement, not an additional application bug.

## 11. Final Evidence and Release v2.0.0

The [final evidence index](docs/final-evidence/README.md) records the
combined development verification, screenshots, full deployment log and
limitations for the 28 November application baseline. PR \#102 merged
the final development evidence updates, and PR \#104 corrected the
contribution-agreement status wording.

All six members have agreed on the Code Review 2 contribution
allocation, which totals 100%. The agreed percentages are recorded in
[Section 8](#8-individual-contribution-percentages), with supporting
proposal and approval screenshots in [Team Collaboration
Evidence](docs/team-evidence/README.md).

The final Kanban board screenshot has been captured. Discord meeting and
technical problem-solving screenshots are documented in the [Team
Collaboration Evidence](docs/team-evidence/README.md).

### 11.1 Published final release

[Group 11 — Final Release
(v2.0.0)](https://github.com/kaungmyatlwin18/Group_11-DevOps/releases/tag/v2.0.0)
was published on 2 December 2026 (Myanmar time; 1 December 2026 UTC). The annotated `v2.0.0` tag points to
master commit
[c9e1066](https://github.com/kaungmyatlwin18/Group_11-DevOps/commit/c9e10660ca6e77a227e31ea18b88233c7371509b).
[PR \#107](https://github.com/kaungmyatlwin18/Group_11-DevOps/pull/107)
promoted the verified `release` branch to `master`. The GitHub release
is marked stable, not prerelease.

The published release records the following final master verification
results:

| Final master verification |     Result |
|---------------------------|-----------:|
| Maven build               |     Passed |
| Tests executed            |        445 |
| Tests passed              |        442 |
| Tests skipped             |          3 |
| Test failures             |          0 |
| Test errors               |          0 |
| Docker deployment         |     Passed |
| Database connection       | Successful |
| Report sections verified  |      32/32 |
| Line coverage             |     95.21% |
| Branch coverage           |     82.39% |

Sections 6 and 9 retain the earlier 28 November development baseline and
its detailed workflow evidence. The table above records the final master
verification results published in the release notes on 2 December 2026.

## 12. Team Collaboration Evidence

The team used Discord and shared technical discussions to coordinate
development, investigate errors and agree on project decisions. The
screenshots below provide supplementary evidence of collaboration. They
are not intended to represent a complete transcript of every team
discussion.

### 12.1 Discord Online Meeting

The following screenshot records Group 11 members participating in a
Discord voice-channel meeting.

- [Discord voice meeting
  participants](docs/team-evidence/01-discord-meetings/discord-voice-meeting-participants.png)

### 12.2 Technical Problem-Solving Discussions

These screenshots record technical issues shared with the team during
development and troubleshooting.

- [Maven compilation error
  discussion](docs/team-evidence/02-problem-solving/maven-compilation-error-discussion.png)
- [Top N capital cities test failure
  discussion](docs/team-evidence/02-problem-solving/top-n-capital-cities-test-failure.png)

### 12.3 Code Review 2 Contribution Agreement

The following screenshots show the proposed contribution percentages and
the team’s subsequent agreement.

- [Contribution percentages
  proposal](docs/team-evidence/03-contribution-agreement/Contribution-percentages-proposal.png)
- [Contribution percentages team
  approval](docs/team-evidence/03-contribution-agreement/contribution-percentages-team-approval.png)

All six members agreed to the final allocation shown in Section 8. The
two 16.66% allocations and four 16.67% allocations total 100%.

Further descriptions and evidence details are provided in the
[team-evidence index](docs/team-evidence/README.md).
