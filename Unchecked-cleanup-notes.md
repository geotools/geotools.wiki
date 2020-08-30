This page contains notes about the unchecked cleanup work, a mix of observations and potential issues.
Jira was not used to avoid creating yet another cemetery of unresolvable issues in it (as it has happened, pretty much regularly, for each large endeavour that tried to use Jira to track progress and TODOs).

gt-main
-------

* Converter implementations are rife of unchecked cast warnings. So far solved them by using ``targetClass.cast(object)``, which solves the issue, but I'm worried it might present a visible runtime overhead down the road (in theory, it's really just a different way of doing a cast, but the JVM might not be specifically optimizing for it)
* 