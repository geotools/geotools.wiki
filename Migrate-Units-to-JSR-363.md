* Contact: [César Martínez Izquierdo](https://github.com/dispiste) [jodygarnett](https://github.com/jodygarnett)
* Tracker: <https://osgeo-org.atlassian.net/browse/GEOT-1234>
* TLDR: Migrate to JSR-363 imports for Java 10.3 compatibility
* Branch: https://github.com/dispiste/geotools/test_units_jsr363

# Description

_Take a couple paragraphs to describe the change, motivations and link out to any design documents. It is especially important to highlight any customer requirements or deadlines._

Previous proposal [Replace JSR-275 Units Library](Replace-JSR-275-Units-Library) looked at alternatives, one of which was to wait for JSR-363 to be approved! That day is now - the proposal was accepted and Units will be included in Java 10.3.

To work with Java 10.3 we will need to migrate to this Units API.

JSR-363 provides the following dependencies:

- javax.measure.unit-api - API and Interfaces
- tec.units - reference implementation, primarily used for mobile
- tec.uom - intended for server and desktop use

This units library is being refined over time, JSR-385 is being prepared with some non-breaking changes (Focused on the SI System redefinition, modularity and support for Java SE 8/9 and above.)

References:

* [Replace JSR-275 Units Library](Replace-JSR-275-Units-Library) 
* [Java-9-Compatibility](Java-9-Compatibility)
* https://jcp.org/en/jsr/detail?id=363 Final Release September 13th, 2016
* https://jcp.org/en/jsr/detail?id=385 Final Release March 18th, 2018

# Status

Choose one of:

* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected,
* [ ] Deferred

Voting:

* Andrea Aime
* Ben Caradoc-Davies
* Christian Mueller
* Ian Turton
* Justin Deoliveira
* Jody Garnett
* Simone Giannecchini

# Tasks

1. Update maven dependency to JSR-363 artifacts
2. Bulk change imports from javax.units.unit to javax.
3. Review an compile errors
4. Add to upgrade instructios for downstream projects [upgrading page](http://docs.geotools.org/latest/userguide/welcome/upgrade.html).

# API Change

## Dependency Change

Before:

      <dependency>
        <groupId>net.java.dev.jsr-275</groupId>
        <artifactId>jsr-275</artifactId>
        <version>1.0-beta-2</version>
      </dependency>

After:

      <dependency>
        <groupId>javax.measure.unit-api</groupId>
        <artifactId>unit-api</artifactId>
        <version>1.0</version>
      </dependency>
      <dependency>
        <groupId>tec.uom</groupId>
        <artifactId>uom-se</artifactId>
        <version>1.0.9</version>
      </dependency>

## API Upgrade

Before:

     import javax.measure.unit.NonSI;
     import javax.measure.unit.SI;
     ...
     public static final Unit<Angle> SEXAGESIMAL_DMS = NonSI.DEGREE_ANGLE.transform(...);
     
After:

     import javax.measure.Unit;
     ...
     public static final Unit<Angle> SEXAGESIMAL_DMS = Unit.DEGREE_ANGLE.transform(...);
     
     