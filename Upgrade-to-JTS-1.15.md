* Contact: [jodygarnett](https://github.com/jodygarnett)
* Tracker: <https://osgeo-org.atlassian.net/browse/GEOT-5954>
* TLDR: Coordinate upgrade to JTS 1.15 which changes package and license
* Link to in progress details [Google Doc](https://docs.google.com/document/d/1hJQgkKkUDRo5Mr-aKF7QoiqK0n72vDjNLPyKCSQKm2c/edit?usp=sharing).

# Description

We would like to upgrade to the current version of JTS!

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


1. [geotools](https://github.com/geotools/geotools)

   * https://osgeo-org.atlassian.net/browse/GEOT-5954
   * PR works on Mac, windows build fails on gt-svg DrawTest
   * PR [#1944](https://github.com/geotools/geotools/pull/1944)

2. [geoserver](https://github.com/geoserver/geoserver)
   
   * https://osgeo-org.atlassian.net/browse/GEOS-8761
   * PR [#2945](https://github.com/geoserver/geoserver/pull/2945)
   * initial failure

         Failed tests:   testGetFeatureContent(org.geoserver.test.Gsml32BoreholeIntervalWfsTest): expected:<[#borehole.shape.GA.17322]> but was:<[]>
   
  * Failure was a regression in clone method, resolved with release of jts-1.15.1   

3. [geowebcache](https://github.com/GeoWebCache/geowebcache)
   
   * https://github.com/GeoWebCache/geowebcache/issues/652
   * PR works on mac, windows build fails on arcgis server tile cache support
   * PR [#663](https://github.com/GeoWebCache/geowebcache/pull/663)

4. [jai-ext](https://github.com/geosolutions-it/jai-ext)
   
   * https://github.com/geosolutions-it/jai-ext/issues/182
   * upgraded to JTS 1.15.0
   * removed use of ExtendedCoordinate as unnecessary 
   * PR [#19ht](https://github.com/geosolutions-it/jai-ext/pull/196)

5. [jaitools](https://github.com/mbedward/jaitools)

   * long term functionality is moving to JAI-EXT above
   * .. but for now we have a PR
   * PR [#234](https://github.com/mbedward/jaitools/pull/234)
   * ✅ jody merged, James is deploying to maven central

6. [geodb](https://github.com/jdeolive/geodb/)

   * PR [#28](https://github.com/jdeolive/geodb/pull/28) upgrading to jts - merged!
   * 🛑 PR [#29](https://github.com/jdeolive/geodb/pull/29] to use as a 0.9 tag
   * Deployed to repo.boundlessgeo.com while we wait for the above
   * ✅ ready, although it would be nice to see 0.9 tag created above

7. [hatbox](http://hatbox.sourceforge.net)

   * Issue requesting update: https://sourceforge.net/p/hatbox/bugs/5/
   * Diff attached to issue 5 above, available here https://github.com/jodygarnett/hatbox
   * Deployed net.sourceforge.hatbox-1.0-b10 to repo.boundlessgeo.com while we wait
   * ✅ ready, although we would like to see the diff applied to svn above

8. [java-vector-tile](https://github.com/ElectronicChartCentre/java-vector-tile)
   * PR to update to JTS 1.15.0 has been merged.
   * Version 1.3.1 is being released [here|https://github.com/ElectronicChartCentre/ecc-mvn-repo/tree/master/releases/no/ecc/vectortile/java-vector-tile/1.3.1]
   * Published to Boundless Repo (done)
   * ✅ ready

9. Provide update instructions in GeoTools user guide

# Status

Choose one of:

* [x] Under Discussion
* [x] In Progress
* [ ] Completed
* [ ] Rejected,
* [ ] Deferred

Voting:

* Andrea Aime: +1
* Ben Caradoc-Davies: +1
* Ian Turton: +1
* Jody Garnett: +1
* Simone Giannecchini: +0

# Tasks

_This section is used to make sure your proposal is complete (did you remember documentation?) and has enough paid or volunteer time lined up to be a success. Use initials to indicate volunteer, or :warning: where volunteer is neededs. Proposals that lack resources to be successful are unlikely to be approved._

1. Follow the migration guide to bulk search and replace pom.xml and java references

```
git grep -l com.vividsolutions | grep pom.xml | xargs sed -i "s/com.vividsolutions/org.locationtech.jts/g"
git grep -l com.vividsolutions | xargs sed -i "s/com.vividsolutions/org.locationtech/g"
```

2. Run code formatter to fix order of imports

3. Update User Guide examples? They should be captured by the sed command above ...

4. Make a note in the geotools [upgrade.rst](https://github.com/geotools/geotools/blob/master/docs/user/welcome/upgrade.rst) instructions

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