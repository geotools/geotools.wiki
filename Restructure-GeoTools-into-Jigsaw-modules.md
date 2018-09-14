* Contact: [jodygarnett](https://github.com/jodygarnett
* Tracker: <https://osgeo-org.atlassian.net/browse/GEOT-TBD>
* TLDR: Repackage jars into modules, adjusting package names as required
* Branch: TBD

# Description

One of the most difficult tasks identified for [Java 9 Compatibility](Java-9-Compatibility) is refactoring the GeoTools library to be compatible with the Jigsaw module system.

References:

* [Java 9 Compatibility](Java-9-Compatibility) (Technical Debt)
* [What Comes After JDK 8](https://www.azul.com/what-comes-after-jdk-8/)
* [It's time! Migrating to Java 11](https://medium.com/criciumadev/its-time-migrating-to-java-11-5eb3868354f9)
* [The State of the Module System](http://openjdk.java.net/projects/jigsaw/spec/sotms)

# Assigned to Release

GeoTools 21

# Status

Choose one of:

* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected,
* [ ] Deferred

Voting:

* Andrea Aime: 
* Ben Caradoc-Davies: 
* Ian Turton: 
* Jody Garnett: 
* Simone Giannecchini: 

# Tasks

1. Adjust definition of Factory.isAvailable()
1. Restructure core library into the following modules:
  
2. Review each module ensuring:
   
 
# API Change

## Factory isAvailable and getAvaialbleStatus

Factory interface extended with default methods for isAvailable() and getAvailableStatus() methods:

````Java
interface Factory {
   Map<RenderingHints.Key,?> getImplementationHints();
   default boolean isAvailable() { return true; }
   default String getAvaialbleStatus() { return null; }
````

Allows modules to both check and report back if they found their required dependencies on the CLASSPATH.

## Move GeoForAll OpenGIS packages to org.geotools.api

Before:

````Java
import org.opengis.filter.Filter;
````

After:

````Java
import org.geotools.api.filter.Filter;
````

This is an alternative to [Resolve-GeoAPI-3.0.0-Incompatibilities] which has not attracted a contributor.

## Preserve Interface and Abstract Class package locations

Unchanged:

````Java
import org.geotools.filter.Filter;
import org.geotools.filter.AbstractFilter;
````

## Move implementations into impl package

Strictly speaking these are no required to be public, they are made available via SPI. Practically speaking these were made public and some client code may depend on some of the methods for mutability.

Before:

````Java
import org.geotools.filter.LikeFilterImpl;
````

After:

````Java
import org.geotools.filter.impl.LikeFilterImpl;
````



