# Pierre et Sabre — Java inheritance

An ILU1 object-oriented programming exercise modelling interactions between different character types.

**Status:** Academic Java project · learning portfolio

## Learning objectives

- Define a common human entity and specialized subclasses.
- Separate shared behavior from role-specific interactions.
- Exercise inheritance and class collaboration in a small console scenario.

## Repository structure

| Path | Purpose |
| --- | --- |
| `src/personnages/` | Base class and role-specific classes |
| `src/histoire/HistoireTP4.java` | Example scenario and entry point |
| `.project`, `.classpath` | Original Eclipse project configuration |

## Run locally

From the repository root, with a JDK installed (JDK 17 recommended):

```bash
mkdir -p out
javac -encoding UTF-8 -d out $(find src -name '*.java')
java -cp out histoire.HistoireTP4
```

The commands are intended for macOS/Linux terminals; the source can also be opened in a Java IDE. Build and runtime behavior have not been independently re-tested as part of this documentation update.

## Context

Coursework preserved as a learning artifact. The implementation and identifiers are primarily in French; it is not presented as production software.
