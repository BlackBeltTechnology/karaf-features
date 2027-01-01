# Karaf Features - Project Documentation

## Project Overview

**Repository:** BlackBeltTechnology/karaf-features
**License:** Apache License 2.0
**Java Version:** 21
**Build System:** Maven 3.9.4+ with Maven Wrapper (`./mvnw`)

1. Provides standardized Apache Karaf OSGi feature descriptors for 20+ third-party Java libraries
2. Each module produces a `feature.xml` artifact that declares OSGi bundles, their Maven coordinates, and inter-feature dependencies
3. Features are validated at build time against Karaf 4.5.1 using the karaf-maven-plugin
4. Targets the JUDO platform ecosystem — deployed to both JUDO Nexus and Maven Central
5. No Java source code — the project consists entirely of XML feature descriptors and Maven build configuration

## Code Instructions

1. First think through the problem, read the codebase for relevant files.
2. Before you make any major changes, check in with me and I will verify the plan.
3. Please every step of the way just give me a high level explanation of what changes you made.
4. Make every task and code change you do as simple as possible. We want to avoid making any massive or complex changes. Every change should impact as little code as possible. Everything is about simplicity.
5. Maintain a documentation file that describes how the architecture of the app works inside and out.
6. Never speculate about code you have not opened. If the user references a specific file, you MUST read the file before answering. Make sure to investigate and read relevant files BEFORE answering questions about the codebase. Never make any claims about code before investigating unless you are certain of the correct answer - give grounded and hallucination-free answers.
7. For implementation use TDD (Test-Driven Development): write or update tests first to define the expected behaviour, verify they fail, then write the minimal implementation to make them pass.
8. Use DRY (Don't Repeat Yourself): extract reusable logic into separate classes, utilities, or components. If the same pattern appears in multiple places, refactor it into a shared helper.

## Core Modules

### Foundational (no cross-module dependencies)

| Module | Type | Purpose |
|--------|------|---------|
| `karaf-features-common/` | feature | Utility bundles: javax-mail, threeten, opentelemetry, brotli4j, perfmark, re2j, lz4, lzma, jzlib |
| `karaf-features-antlr/` | feature | ANTLR parser generators (v2, v3, v4) and StringTemplate |
| `karaf-features-bouncycastle/` | feature | BouncyCastle cryptography (versions 1.69 through 1.81) |
| `karaf-features-jackson/` | feature | Jackson JSON: core, Jakarta REST provider, JAX-RS provider for libraries that still use `javax.ws.rs`, JAX-WS data binding, data type modules |
| `karaf-features-eclipse-emf/` | feature | Eclipse Modeling Framework (versions 2.12 through 2.40) |
| `karaf-features-javassist/` | feature | Javassist bytecode engineering library |
| `karaf-features-tinybundles/` | feature | TinyBundles for programmatic OSGi bundle creation |
| `karaf-features-subethamail/` | feature | SubEtha Mail embedded SMTP server |
| `karaf-features-jdbc/` | feature | JDBC drivers: H2, PostgreSQL, Oracle (11.2–18.3), HSQLDB (2.3–2.7) |

### Mid-level (depend on foundational modules)

| Module | Type | Purpose |
|--------|------|---------|
| `karaf-features-apache-commons/` | feature | 28 Apache Commons libraries (beanutils, codec, collections, compress, io, lang3, csv, etc.) |
| `karaf-features-apache-httpclient/` | feature | Apache HttpClient 3 and 4; depends on apache-commons for codec |
| `karaf-features-apache-arrow/` | feature | Apache Arrow 17; depends on apache-commons (codec) and jackson (core) |
| `karaf-features-apache-cxf/` | feature | Apache CXF 4 on Jakarta (CXF 4 has no Karaf features of its own): `cxf-specs`, `cxf-core`, `cxf-http`, `cxf-jaxrs`, `cxf-jackson`, `cxf-rs-security-cors`, `cxf-features-logging`, `cxf-features-metrics` |
| `karaf-features-apache-poi/` | feature | Apache POI 3/4/5; depends on bouncycastle and apache-commons |

### High-level (complex dependency chains)

| Module | Type | Purpose |
|--------|------|---------|
| `karaf-features-google/` | feature | Google ecosystem: Guava (18–33), Guice (4/5/6/7), Gson, gRPC, BigQuery, Ads, Cloud APIs; depends on common, httpclient, jackson, bouncycastle, arrow |
| `karaf-features-jxls/` | feature | JXLS 2/3 Excel template engine; depends on apache-commons and apache-poi |
| `karaf-features-jasperreports/` | feature | JasperReports 6/7; depends on jackson, apache-commons, google (guava) |
| `karaf-features-xdocreport/` | feature | XDocReport with DOCX/ODT converters, PDF export, template engines (Freemarker, Velocity); depends on apache-commons, httpclient, poi, antlr |
| `karaf-features-eclipse-epsilon/` | feature | Eclipse Epsilon model transformation; depends on jackson, google, antlr, commons, poi, emf |
| `karaf-features-eclipse-xtext/` | feature | Eclipse Xtext DSL framework; depends on eclipse-emf, google (guava, guice), antlr |

### Not built

| Module | Type | Purpose |
|--------|------|---------|
| `karaf-features-openapi-generator/` | feature | OpenAPI Generator; disabled, commented out in the module list of `pom.xml` |

## Technology Stack

### Core Technologies
- Apache Karaf 4.5.1 — target OSGi container
- OSGi Feature Descriptors — `feature.xml` format for declaring bundles
- Maven Feature Packaging — `<packaging>feature</packaging>` via karaf-maven-plugin

### Build & Quality
- Maven 3.9.4+ with Maven Wrapper
- karaf-maven-plugin 4.5.1 — feature generation and verification
- flatten-maven-plugin 1.3.0 — CI-friendly `${revision}` version resolution
- build-helper-maven-plugin 3.3.0 — source attachment
- sign-maven-plugin 1.1.0 — GPG artifact signing
- nexus-staging-maven-plugin 1.6.13 — deployment to Sonatype/JUDO Nexus

## Build Commands

```bash
# Full build with feature validation
./mvnw clean install

# Run tests only (feature descriptor verification)
./mvnw clean test

# Build a single module
./mvnw -pl karaf-features-google -am clean install

# Skip all modules (parent POM only)
./mvnw -DskipModules=true clean install

# Build with custom version
./mvnw -Drevision=2.1.0 clean install

# Release to JUDO Nexus
./mvnw -B -Drevision=2.0.2 -Psign-artifacts -Prelease-judong deploy

# Release to Maven Central
./mvnw -B -Drevision=2.0.2 -DdeployOnly -Prelease-central,sign-artifacts deploy
```

### Maven Profiles

| Profile | Purpose |
|---------|---------|
| `modules` | Activates all 19 feature modules (default, unless `-DskipModules=true`) |
| `sign-artifacts` | GPG-signs artifacts using sign-maven-plugin |
| `release-central` | Deploys to Maven Central via Sonatype OSSRH |
| `release-judong` | Deploys to JUDO Nexus repository |
| `generate-github-asciidoc-diagrams` | Generates PNG diagrams from documentation |
| `update-source-code-license` | Updates Apache 2.0 license headers in source files |

## Key Configuration Files

| File | Purpose |
|------|---------|
| `pom.xml` | Parent POM: version properties (`revision`, `karaf-version`, `jackson-version`), module list, profiles, plugin management |
| `.mvn/jvm.config` | JVM settings for Maven: `-Xms1024m -Xmx2048m -Dfile.encoding=UTF-8` |
| `.mvn/wrapper/maven-wrapper.properties` | Maven Wrapper version configuration |
| `karaf-features-*/pom.xml` | Module POMs: inherit parent, set `<packaging>feature</packaging>` |
| `karaf-features-*/src/main/feature/feature.xml` | OSGi feature descriptors — the primary source files |
| `.github/workflows/build.yml` | Main CI workflow: build, deploy, tag, release |
| `.github/workflows/release.yml` | Manual release workflow |

## Development Environment

**Required:**
- Java 21 JDK (Azul Zulu recommended)
- Maven 3.9.4+ (or use included `./mvnw`)

**Module layout:**
Every module has exactly the same structure: a `pom.xml` with `<packaging>feature</packaging>` and a `src/main/feature/feature.xml`. There is no Java source code to compile — the karaf-maven-plugin generates and verifies feature descriptors from the XML definitions.

## Git Workflow

- **Main Branch:** `develop`
- **Versioning:** CI-friendly `${revision}` property (currently `3.0.0-SNAPSHOT`)
- **Branching:** GitFlow — `develop`, `feature/JNG-xxx`, `release/x.y.z`, `bugfix/JNG-xxx`, `hotfix/JNG-xxx`, `master`
- **Commit Rule:** Every commit must reference a JIRA ticket (`JNG-xxx`)
- **CI:** GitHub Actions on self-hosted `judong` runner, 30-minute timeout
- **Deployment:** JUDO Nexus for all builds, Maven Central for release branches only

## Important Notes

1. The only meaningful source files are `feature.xml` descriptors — editing a module means editing its feature XML
2. Feature verification runs automatically during `mvn test` — it checks that all declared bundles are resolvable against Karaf 4.5.1
3. The `${revision}` property in the parent POM is the single source of truth for the project version; it gets flattened by the flatten-maven-plugin during build
4. `karaf-features-openapi-generator` exists but is commented out in the module list
5. Inter-module dependencies are declared at the feature level (one feature referencing another by name), not at the Maven module level
6. The `jackson-version` property (currently `2.23.1`) is defined centrally but used via `${jackson-version}` in individual feature.xml files through Maven resource filtering

## Related Documentation

- [README.adoc](README.adoc) — features of each module and how to use them
- [CONTRIBUTING.adoc](CONTRIBUTING.adoc) — Development setup and contribution guidelines
- [.github/CIFLOW.adoc](.github/CIFLOW.adoc) — CI/CD workflow documentation with diagrams
- [LICENSE.txt](LICENSE.txt) — Apache License 2.0

<!-- dox-doctrine -->
## Documentation Update Protocol (WRITE discipline)

Per-directory `AGENTS.md` files form a tree. Each directory `AGENTS.md` is the
per-file record for the files in that directory. This module-root `AGENTS.md`
holds doctrine + architecture pointers only — never a per-file index.

**Keep the root lean.** This file loads into every agent turn — every byte costs
tokens on every turn. A verbose root file buries the rules the model must follow
(signal dilution) and measurably degrades adherence; a lean file keeps doctrine
salient. Default assumption: your update does NOT belong in the root — route it
by the table below.

**Route every doc update by kind:**

| Kind of update | Goes in |
|---|---|
| New file in a directory, or its per-file detail / change history | Nearest directory `AGENTS.md`. Add a `` | `<basename>` | <purpose> | `` row, path-alphabetical. |
| Data flow, protocol, architecture rationale | `docs/architecture.md` or a `docs/<topic>.md` |
| End-user / developer setup | `README.md` |
| Cross-cutting rule every agent needs every turn (rare) | this module-root `AGENTS.md` |

**Read before editing (chain walk).** Before editing a file, read the nearest
`AGENTS.md` chain root→leaf so you know the file's recorded purpose, contracts,
and change history. Do not edit blind.

**Update after editing (closeout pass).** After changing a file, update its row
in the nearest directory `AGENTS.md`: find the file's row, update its purpose in
place; if absent, add it in path-alphabetical order. New directory → scaffold
its `AGENTS.md`. One row per file. The purpose carries a one-line summary, key
exported symbols, contracts/invariants, and `See change: <id>` history.

**Row style (caveman).** Short declarative fragments. Drop articles. Subject →
verb → object, present tense. One fact per row. Prefer concrete tokens (paths,
symbols, env vars) over prose. Keep identifiers verbatim.

**Size rule — split an over-large directory `AGENTS.md` file-based.** pi
auto-injects a directory `AGENTS.md` on every turn when cwd sits at/below it, so
an over-large directory `AGENTS.md` is not supported. Split it file-based: a row
exceeding the length threshold promotes to a per-file `<File>.AGENTS.md`
sidecar carrying that file's full detail (including every `See change:`). The
sidecar is pull-only — its name is not `AGENTS.md`, so pi never auto-injects it
— yet it stays search-indexed (`agents` doc_type). The directory `AGENTS.md`
keeps a one-line summary plus a `→ see `<File>.AGENTS.md`` pointer. Rows within
the threshold stay verbatim (lossless).

## Finding docs (READ discipline)

`kb_*` tools are faster and cheaper than raw search — they return a one-line
purpose + key exports per file, not raw bytes. **This fires on the ACTION, not
the intent** — before you `grep`/`rg` for a symbol, `cat`/read a file to learn
what it does, or chase an import, the kb call goes first. It fires **even
mid-task when you already know the file**; knowing the file does not exempt you.
When your reflex is the left column, run the right column instead:

| You're about to… | Do this FIRST instead |
|---|---|
| `grep -rn "SymbolName" src/` — find where a fn / type / const lives | `kb_search --doc-type agents "SymbolName"` — tree indexes key exports per file |
| `grep -rn "feature\|topic" src/` — how does X work / where's X handled | `kb_search "feature topic"` |
| `cat` / read a file just to learn its purpose before editing | `kb agents <path>` — one-line purpose + exports + change history |
| chase imports / callers across files | `kb_neighbors <path\|heading>` |
| read one doc section in full | `kb_get <path> <section>` |

**Fall-through (explicit):** if the kb call returns nothing relevant, `rg` /
source read is allowed — then add the missing directory `AGENTS.md` row per the
WRITE discipline. kb does NOT replace grep; it goes first.

<!-- dox-check -->
## Pull request check for `AGENTS.md` rows

`.github/workflows/dox.yml` reports on a pull request: a changed file whose row was not updated, a new file in
`src/` without a row, a new source directory in `src/` without an `AGENTS.md`, and a row that names a missing file.
Files in the repository root are not checked. With `--mode warn` in the workflow it only reports, with `--mode fail`
it fails the pull request. Run it before you push: `python3 .github/scripts/check-dox.py --base origin/develop`
(`origin/master` in a repository without `develop`).

Rows still right after the change? End a commit message with an empty line and then this line:
`Dox-Unchanged: <reason>`
It counts for every unchanged row of the pull request, so read them all first.
