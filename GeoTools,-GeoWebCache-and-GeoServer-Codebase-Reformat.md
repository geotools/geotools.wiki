* TLDR: Perform reformat on all active branches
* Branch: https://github.com/aaime/geotools/tree/intellij_format

# Description

Perform mass reformats of all active branches to address:

* Inconsistent formatting across the project
* Number of files unreadable and hard to edit (mostly mixing tabs and space)
* Friction on pull requests about current rule of “fix what you edit but don’t touch the rest”

The approach used is to adopt the Google styling convention, in particular the AOSP variant, and use the available maven integration for one time reformat and continuous build checks:

* [Google Java style](https://google.github.io/styleguide/javaguide.html) (but remember we adopt the AOSP spacing, so, 4 spaces indent, 8 spaces for continuation)
* [Maven formatting tool](https://github.com/coveo/fmt-maven-plugin)

These are reference branches already reformatted with the tool:

* [GeoTools AOSP style](https://github.com/aaime/geotools/tree/aosp_format)
* [GeoServer AOSP style](https://github.com/aaime/geoserver/tree/aosp_format)
* [GeoWebCache AOSP style](https://github.com/aaime/geowebcache/tree/aosp_format)

The following approaches were also considered:

* Maven and formatter-maven-plugin
* One time IntelliJ reformat and checkstyle (thousands of manual fixes still needed after reformat to make the build pass under checkstyle)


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

1. Manually reformat master, add check style to build
2. Manually reformat stable branch
2. Manually reformat maintenance branch
4. No documentation changes are required (build will now fail if style conventions not followed)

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