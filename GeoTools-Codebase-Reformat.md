* Contact: [whoami](https://github.com/whoami
* Tracker: <https://osgeo-org.atlassian.net/browse/GEOT-1234>
* TLDR: Perform reformat on all active branches
* Branch: <https://github.com/geotools/geotools/tree/matrix>

# Description

Perform mass reformats of all active branches to address:

* Inconsistent formatting across the project
* Number of files utterly unreadable and hard to edit (mostly mixing tabs and space)
* Friction on pull requests about current rule of “fix what you edit but don’t touch the rest”

The approach used is to enforce our coding style (sun conventions with 100 columns rather than 80) using IDE formatter, which is [available for command line](https://www.jetbrains.com/help/idea/command-line-formatter.html) use:

```
format.sh  -r . -m "*.java,pom.xml" -s $gt_source/build/eclipse/intellij_formatter.xml
```

And then use check style as part of the build to prevent regressions.

Andrea has provided a reference branch:

* https://github.com/aaime/geotools/tree/intellij_format

The following approaches were also considered:

* maven and formatter-maven-plugin
* maven with fmt-maven-plugin


References:

* [GT/GS/GWC formatting](https://docs.google.com/document/d/1_ub38YX2juf7uM8S8fywUTNzF5j9Zho-Jo5O_dXvI-Y/edit#) - Andrea's research into alternatives
* [Coding style](http://docs.geotools.org/latest/developer/conventions/code/style.html) Developers Guide
* [geotools-devel email discussion](https://sourceforge.net/p/geotools/mailman/message/36249377/)
* https://github.com/geoserver/geoserver/wiki/GSIP-2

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

1. Update implementation
2. Verify with test case
3. Remove deprecated code
4. Documentation changes
   * API change make a note [upgrading page](http://docs.geotools.org/latest/userguide/welcome/upgrade.html).
   * Update the user guide with code example

# Build Change

```
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-checkstyle-plugin</artifactId>
                <version>3.0.0</version>
                <dependencies>
                   <dependency>
                         <groupId>org.geotools.maven</groupId>
                         <artifactId>checkstyle</artifactId>
                         <version>${project.version}</version>
                   </dependency>
                 </dependencies>
                <executions>
                  <execution>
                    <id>validate</id>
                    <phase>validate</phase>
                    <configuration>
                      <configLocation>gt_checks.xml</configLocation>
                      <encoding>UTF-8</encoding>
                      <consoleOutput>true</consoleOutput>
                      <failsOnError>true</failsOnError>
                      <linkXRef>false</linkXRef>
                    </configuration>
                    <goals>
                      <goal>check</goal>
                    </goals>
                  </execution>
                </executions>
             </plugin>
```

# API Change

Before (tabs):

```
		Set<Artifact> dependencies = project.getDependencyArtifacts();
```

After (spaces):

```
         Set<Artifact> dependencies = project.getDependencyArtifacts();
```