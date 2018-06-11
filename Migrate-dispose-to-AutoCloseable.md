* Contact: [Ben Caradoc-Davies](https://github.com/bencaradocdavies)
* Tracker: <https://osgeo-org.atlassian.net/browse/GEOT-coming-soon>
* TLDR: Migrate all dispose methods to AutoCloseable to support try-with-resources
* Branch: <https://github.com/geotools/geotools/tree/master>

# Description

Many interfaces and classes in GeoTools use the Dispose pattern with a `dispose` method but do not implement [`AutoCloseable`](https://docs.oracle.com/javase/8/docs/api/java/lang/AutoCloseable.html), preventing their use in a [try-with-resources statement](https://docs.oracle.com/javase/tutorial/essential/exceptions/tryResourceClose.html). Some interfaces such as `FeatureReader` already implement `Closeable` and thus `AutoCloseable`, but many including `DataAccess` do not. try-with-resources improves code quality because it simplifies code by automating common boilerplate.

This change migrates GeoTools from `dispose` to `AutoCloseable` in two stages.

# Stage One: GeoTools 20

This stage adds `AutoCloseable` and deprecates `dispose`, maintaining backwards compatibility. 

* Introduce a `Disposable` interface that extends `AutoCloseable`:
```
    default void close() throws Exception {
            dispose();
    }
    void dispose() throws Exception;
```
* Update every interface with a `dispose` method to `extends Disposable`
    * Interfaces override `close` so that its exception specification matches dispose
* Update every class with a `dispose` method to `implements Disposable` (unless already inherited)

# Stage Two: GeoTools 21 (or later)

This stage removes the deprecated `dispose` and completes the migration to `AutoCloseable`.

* Replace use of `Disposable` with `AutoClosable`
* Remove `Disposable`
* Rename every `dispose` method to `close`

References:

* [geotools-devel mailing list discussion](https://sourceforge.net/p/geotools/mailman/geotools-devel/thread/8c2493a0-14c7-a882-dc4c-80f57999bb61%40transient.nz/)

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
* Christian Mueller: 
* Ian Turton: 
* Justin Deoliveira: 
* Jody Garnett: 
* Simone Giannecchini: 

# Tasks

1. Update implementation
1. Documentation changes
   * API change make a note [upgrading page](http://docs.geotools.org/latest/userguide/welcome/upgrade.html).
   * Update the user guide with code example

# API Change

Before:

    void dispose();

After:

    void close();
