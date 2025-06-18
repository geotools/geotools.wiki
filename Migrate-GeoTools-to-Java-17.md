* Contact: [Gabriel Roldan](https://github.com/groldan)
* Tracker: <https://osgeo-org.atlassian.net/browse/GEOT-7764>
* TLDR: Upgrade GeoTools build to Java 17 baseline for GeoServer 3 Spring Framework 6 compatibility
* Branch: <https://github.com/groldan/geotools/tree/geoserver3/java17>

# Description

This proposal upgrades GeoTools to use Java 17 as the minimum baseline Java version.
This change is essential for the GeoServer 3 crowdfunding effort to migrate to Spring Framework 6, which requires Java 17 as its minimum version.

While GeoServer, GeoTools, and GeoWebcache can run on Java 17, compilation requires addressing module system restrictions and updating build tooling.

**GeoTools 34.x**

The upgrade is split into two phases within GeoServer 3 Milestone 1 activities:

**Phase 1:** Build infrastructure stabilization
- Maven build configuration updates to enforce Java 17
- GitHub Actions workflow updates to use Java 17  
- Jenkins build configuration for main branch
- Plugin version upgrades for Java 17 compatibility
- JVM configuration for module system compatibility

**Phase 2:** Code modernization (after Phase 1 is stable)
- Run OpenRewrite "Migrate to Java 17" recipe without JakartaEE upgrades, applying Java 17 language features (text blocks, pattern matching, etc.)
- Keep javax packages (JakartaEE migration reserved for GeoTools 35.x below)

These changes are scheduled for GeoTools 34.0 release in September.

**GeoTools 35.0**

- JakarataEE migration as part of GS3 Milestone 2 activities
References:

* [GeoServer 3 Crowdfunding](https://geoserver.org/sponsor/gs3-crowdfunding)
* [Spring Framework 6 Java 17 requirement](https://spring.io/blog/2021/09/02/a-java-17-and-jakarta-ee-9-baseline-for-spring-framework-6)
* [OpenRewrite Java 17 Migration](https://docs.openrewrite.org/recipes/java/migrate/upgradetojava17)

# Assigned to Release

GeoTools 34

# Status

* [x] Under Discussion
* [x] In Progress
* [ ] Completed
* [ ] Rejected
* [ ] Deferred

## Voting:

* Andrea Aime:
* Ian Turton: +1
* Jody Garnett: +1
* Nuno Oliveira:
* Simone Giannecchini: +0
* Torben Barsballe: +1

Community support:

* Gabriel Roldan + 1 (initial motion)
* Peter Smythe: +1
* Jukka: +1

# Tasks

**Phase 1 (Build Stabilization):**

1. Update build configuration
   - Configure maven-enforcer-plugin for Java 17
   - Update GitHub Actions workflows  
   - Upgrade plugin versions for compatibility
2. Add JVM module system configuration
   - Create `.mvn/jvm.config` with required `--add-exports/--add-opens`
3. Update build tooling
   - Upgrade Error Prone, Jacoco, Checkstyle plugins
   - Fix or ignore new Error Prone reported issues as appropriate
   - Remove incompatible cobertura plugin
4. Update Jenkins builds for main branch
5. Documentation updates
   - Update developer documentation with Java 17 requirements
   - Note breaking change in [upgrading page](http://docs.geotools.org/latest/userguide/welcome/upgrade.html)

**Phase 2 (Code Modernization - after Phase 1 stable):**

1. Apply OpenRewrite Java 17 migration recipe
   - Exclude JakartaEE upgrades (reserved for Milestone 2)
   - Modernize language features where appropriate
   - Keep javax packages unchanged

# API Change

No direct API changes. Build and runtime environment requirements change:

Before:

- Minimum Java 11
- Maven 3.6+

After:

- Minimum Java 17
- Maven 3.8+
- Additional JVM module system configuration for build tools
