# movie-api

## Java 21 — Local setup (Windows PowerShell)

This project is compiled and tested against Java 21. To use Java 21 locally on Windows (PowerShell), set `JAVA_HOME` to your JDK 21 installation and add its `bin` to `PATH`.

Temporary (current PowerShell session):

```
$env:JAVA_HOME='C:\jdk\jdk-21\jdk-21.0.8'
$env:PATH = $env:JAVA_HOME + '\\bin;' + $env:PATH
.
\mvnw.cmd -v
.
\mvnw.cmd -DskipTests package
```

To persist `JAVA_HOME` system-wide use Windows System Properties → Environment Variables, or set it in your CI environment.

## GitHub Actions (CI) — example

Create a workflow like `.github/workflows/ci-java.yml` to ensure CI uses Java 21:

```yaml
name: CI

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4
      - name: Set up JDK 21
        uses: actions/setup-java@v4
        with:
          java-version: '21'
          distribution: 'temurin'
      - name: Build with Maven
        run: ./mvnw -B -DskipTests package
      - name: Run tests
        run: ./mvnw test
```

If you'd like, I can also add a Windows-specific script or update CI to run code-style or static analysis steps.
