* Contact: [jodygarnett](https://github.com/jodygarnett)
* Tracker: <https://osgeo-org.atlassian.net/browse/GEOT-TBD>
* TLDR: Repackage jars into modules, adjusting package names as required
* Branch: TBD

# Description

One of the most difficult tasks identified for [Java 9 Compatibility](Java-9-Compatibility) is refactoring the GeoTools library to be compatible with the Jigsaw module system.



The key restriction is no two jars can "publish" the same public package. As an example gt-api and gt-main have a conflict, both make use of the org.geotools.filter package - so one or the other of them would not load!

The new module system is a three lane road:

* CLASSPATH: This is the instructured free for all we know and love.
* MODULE PATH Automatic Modules: This is the middle lane, jars are handled as modules with a couple of assumptions (a name is assigned, and all their public packages are published). Since they are in the middle lane they can merge left or right - accessing anything on the CLASSPATH ... and anything on the MODULEPATH!
* MODULE PATH Normal Modules: This is the restricted world where jars have a module-info.java file documenting exactly what they publish, what reflection they allow, and importantly what other modules they require. These modules can depend on Automatic modules in the middle lane, but cannot access the CLASSPATH

There is a catch-22 for use of the module system known as the [module hell problem](http://blog.joda.org/2017/05/java-se-9-jpms-automatic-modules.html) - although steps have been taken to make the transition easier it is important that java libraries such as GeoTools make a release as early as possible that includes an automatic module name (even if they still build with Java 8).

Given this landscape projects have three approaches to be used on the MODULEPATH:

1) Do nothing, this works for single jar projects. The jar can be added to the module path and used by depending on using a module name based on the jar filename. This is how untouched jars built in Java 8 appear when placed on the MODULEPATH.

```
  module example.application {
    requires gt-opengis-21.0;
    requires gt-main-21.0;
    requires gt-jdbc-postgis-21.0;
  }
```

As shown above this approach ends up including the version number in the dependency. As module dependencies are transitive it makes subsequent updates very difficult to orachastrate. 

2) Provide an automatic module name using a MANIFEST.MF entry, the provides stable module name for use in Java 11, while still being built in Java 8.

```
  module example.application {
    requires org.geotools.api;
    requires org.geotools;
    requires org.geotools.jdbc.postgis;
  }
```

This is the approach we intend to use for the restructure. It is also the approach we intend to use long term for plugins (since an automatic module can act as a bridge between the module system and JDBC Driver on the CLASSPATH).

3) Make a selective build that builds a normal Java 8 jar as *gt-main-21.0-java8.jar*, and a Java 11 jar as *gt-main-21.jar* which includes a module-info.java file.

```
  module example.application {
    requires org.geotools.api;
    requires org.geotools;
    requires org.geotools.jdbc.postgis;
  }
```

This approach allows some packages to remain unpublished (only accessible internally or via an SPI factory).

References:

* [Java 9 Compatibility](Java-9-Compatibility) (Technical Debt)
* [What Comes After JDK 8](https://www.azul.com/what-comes-after-jdk-8/)
* [It's time! Migrating to Java 11](https://medium.com/criciumadev/its-time-migrating-to-java-11-5eb3868354f9)
* [The State of the Module System](http://openjdk.java.net/projects/jigsaw/spec/sotms)
* [jpms module naming](http://blog.joda.org/2017/04/java-se-9-jpms-module-naming.html)
* [jpms automatic modules](http://blog.joda.org/2017/05/java-se-9-jpms-automatic-modules.html) - explanation of module hell problem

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

## MANIFEST.MF Automatic module names and sealed packages

Changes to pom.xml:

```
    <build>
         <plugins>
             <plugin>
                 <artifactId>maven-jar-plugin</artifactId>
                 <configuration>
                   <archive>
                     <manifestEntries>
                       <Automatic-Module-Name>org.geotools.geotools.api</Automatic-Module-Name>
                     </manifestEntries>
                   </archive>
                 </configuration>
             </plugin>
         </plugins>
     </build>
```

## Factory isAvailable and getAvaialbleStatus

To better act as a bridge with the CLASSPATH the following change is proposed to the GeoTools factory interface.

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

It is tempting to flatten our package hierarchy somewhat:

```
org.geotools.api.feature
org.geotools.api.feature.simple ----> * org.geotools.api.feature
org.geotools.api.feature.type
```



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

When transition from Java 8 is complete the impl packages would not be included in the module-info.java list of published packages. Specific access can of course be granted for test cases.