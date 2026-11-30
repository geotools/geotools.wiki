* Contact: [jodygarnett](https://github.com/jodygarnett
* Tracker: https://osgeo-org.atlassian.net/jira/browse/GEOT-8042
* PR
  * https://github.com/geotools/geotools/pull/6090
* TLDR: Adopt Maven CI Friendly versioning fir release process
* Branch: All active branches

# Description

Maven offers an easier to manage "CI Friendly" versioning, allowing us to update just the root `pom.xml` when making a release:
```Java
<revision>35.3-SNAPSHOT</revision>
```

I would also like to transition to the maven standard: `35.3-SNAPSHOT` --> `35.3` --> `35.4-SNAPSHOT` so that the `35.x` branch has a clear change history with tags visible as we go.

References:

* [Maven CI Friendly Versions](https://maven.apache.org/guides/mini/guide-maven-ci-friendly.html) (Maven 3.5.0 feature)
* https://osgeo-org.atlassian.net/browse/GEOS-12257
* https://github.com/geotools/geotools/pull/6090 

# Assigned to Release

All active branches.

# Status

Choose one of:

* [x] Under Discussion
* [x] In Progress
* [ ] Completed
* [ ] Rejected,
* [ ] Deferred

Voting:

* Andrea Aime: +1
* Ian Turton: +1
* Jody Garnett: +1 initial motion
* Nuno Oliveira: 
* Simone Giannecchini:
* Torben Barsballe: +1

# Tasks

1. Introduce revision and maven-flatten-plugin following [instructions](https://maven.apache.org/guides/mini/guide-maven-ci-friendly.html)
2. Update build scripts and release guide
3. Backport to active branches

# API Change

Before:

````Java
  <groupId>org.geotools</groupId>
  <artifactId>geotools</artifactId>
  <version>35-SNAPSHOT</version>
````

After:

````Java
  <groupId>org.geotools</groupId>
  <artifactId>geotools</artifactId>
  <version>${revision}</version>
  <properties>
    <revision>35.3-SNAPSHOT</revision>
  </properties>
````