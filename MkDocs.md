* Contact: [Jody Garnett](https://github.com/jodygarnett)
* Tracker: [<https://osgeo-org.atlassian.net/browse/GEOT-1234>](https://osgeo-org.atlassian.net/browse/GEOT-7466)
* TLDR: Change from sphinx-build to mkdocs for documentation generation
* Branch: <https://github.com/geotools/geotools/tree/mkdocs>

# Description

Change from sphinx-build and reStructuredText to mkdocs and MarkDown.

```bash
mkdocs serve
```

BEFORE:
```rst
##########
User Guide
##########

The GeoTools User Guide provides :doc:`tutorials introducing spatial concepts</tutorial/index>`,
:doc:`project background </welcome/index>`, and a reference section :doc:`covering each module </library/index>`, plugin
and :doc:`extension </extension/index>`.

.. sidebar:: Welcome to the User Guide
   
   Please report any issues with this documentation using the project issue tracker.
   
   * :doc:`Create an Issue </welcome/support>` .
   * `Known Documentation Issues <https://osgeo-org.atlassian.net/issues/?jql=project%20%3D%20GEOT%20AND%20component%20%3D%20docs>`_ (Issue Tracker)
   * `Jody Garnett <mailto: jody.garnett@gmail.com>`_ (Module Maintainer)
   
   For small typos and source code corrections email the module maintainer above.
   
   Version: |release|
```

AFTER:
```md
# User Guide

The GeoTools User Guide provides [tutorials introducing spatial concepts](tutorial),
[project background](welcome), and a reference section [covering each module](library), plugin
and [extension](extension)`.

!!! info inline end "Welcome to the User Guide"
   
   Please report any issues with this documentation using the project issue tracker.
   
   * :[Create an Issue](welcome/support).
   * [Known Documentation Issues](https://osgeo-org.atlassian.net/issues/?jql=project%20%3D%20GEOT%20AND%20component%20%3D%20docs) (Issue Tracker)
   * [Jody Garnett](mailto:jody.garnett@gmail.com) (Module Maintainer)
   
   For small typos and source code corrections email the module maintainer above.
   
   Version: {{ version }}
```

References:

* [OGC documents](http://github.com/jodygarnett/translate)
* https://squidfunk.github.io/mkdocs-material/
* https://www.mkdocs.org
* GeoNetwork: [sphinx-build](https://geonetwork-opensource.org/manuals/4.0.x/en/overview/index.html) vs [mkdocs](https://jodygarnett.github.io/core-geonetwork/4.2.5/)

# Assigned to Release

If I can get this done for the 30.0 release (next week) it would be a good time to do so; much of the documentation needs updating and this would be a good visual change to go along with the code change. 

GeoTools 30.0

# Status

Choose one of:

* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected,
* [ ] Deferred

Voting:

* Andrea Aime:
* Ian Turton:
* Jody Garnett:
* Nuno Oliveira:
* Simone Giannecchini:
* Torben Barsballe:

# Tasks

_This section is used to make sure your proposal is complete (did you remember documentation?) and has enough paid or volunteer time lined up to be a success. Use initials to indicate volunteer, or :warning: where volunteer is neededs. Proposals that lack resources to be successful are unlikely to be approved._

1. Run the script on geotools user docs
2. Update script to handle literal includes for code examples, using the mkdocs-include plugin
3. Update maven to call mkdocs rather than sphinx-build, packaging and so on remains unchanged
5. Backport to 30.x branch (in time for release)
