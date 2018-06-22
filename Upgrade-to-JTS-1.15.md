* Contact: [jodygarnett](https://github.com/jodygarnett
* Tracker: <https://osgeo-org.atlassian.net/browse/GEOT-5954>
* TLDR: Coordinate upgrade to JTS 1.15 which changes package and license
* Link to in progress details [Google Doc](https://docs.google.com/document/d/1hJQgkKkUDRo5Mr-aKF7QoiqK0n72vDjNLPyKCSQKm2c/edit?usp=sharing).

# Description

JTS 1.15 has migrated to LocationTech:

- the package has changed to org.locationtech.jts
- the license has changed to our choice of BSD or EPL, this proposal recommends we go with BSD

The project now has official releases at maven central (we are not sure who uploaded prior releases):

* org.locationtech.jts.jts-core-1.15.0.jar
* org.locationtech.jts.jts-io-common-1.15.0.jar

References:

* [JTS Topology Suite](https://projects.eclipse.org/projects/locationtech.jts) (LocationTech)
* [JTS 1.15.0](https://github.com/locationtech/jts/releases/tag/jts-1.15.0) (GitHub)
* [JTS Migration Guide](https://github.com/locationtech/jts/blob/master/MIGRATION.md) (GitHub)

## Coordinated upgrade

GeoTools does not exist in isolation, as part of the FOSS4GNA code sprint Jim short listed a number of community projects which need to update in a coordinated fashion:


1. https://github.com/geotools/geotools

   * https://osgeo-org.atlassian.net/browse/GEOT-5954

2. https://github.com/geoserver/geoserver
   
   * https://osgeo-org.atlassian.net/browse/GEOS-8761

3. https://github.com/GeoWebCache/geowebcache
   
   * https://github.com/GeoWebCache/geowebcache/issues/652

4. https://github.com/geosolutions-it/jai-ext
   
   * https://github.com/geosolutions-it/jai-ext/issues/182

5. https://github.com/mbedward/jaitools

   * functionality moving to JAI-EXT above

6. https://github.com/jeo/jeo

   * Issue requesting update https://github.com/jeo/jeo/issues/99

7. http://hatbox.sourceforge.net 

   * Issue requesting update: https://sourceforge.net/p/hatbox/bugs/5/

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

_This section is used to make sure your proposal is complete (did you remember documentation?) and has enough paid or volunteer time lined up to be a success. Use initials to indicate volunteer, or :warning: where volunteer is neededs. Proposals that lack resources to be successful are unlikely to be approved._

1. Follow the migration guide to bulk search and replace pom.xml and java references

```
git grep -l com.vividsolutions | grep pom.xml | xargs sed -i "s/com.vividsolutions/org.locationtech.jts/g"
git grep -l com.vividsolutions | xargs sed -i "s/com.vividsolutions/org.locationtech/g"
```

2. Update User Guide examples

# API Change

## Maven Dedependency

Before: 
    <dependency>
      <groupId>com.vividsolutions</groupId>
      <artifactId>jts-core</artifactId>
      <version>1.14.0</version>
    </dependency> 

After: 
    <dependency>
      <groupId>org.locationtech.jts</groupId>
      <artifactId>jts-core</artifactId>
      <version>${jts.version}</version>
    </dependency>

(With ${jts.version} >= 1.15.0.)

## Library Use

Before:

    import com.vividsolutions.jts.*;

After:

    import org.locationtech.jts.*;

## gt-jdbc-h2

Depends on:

      +- org.opengeo:geodb:jar:0.7-RC2:compile
         \- net.sourceforge.hatbox:hatbox:jar:1.0.b7:compile

