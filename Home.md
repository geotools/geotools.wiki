Welcome to the GeoTools wiki used for collaboration by the development team.

Development:

* [[Proposals]] - change proposals
* [Technical Debt](Technical-Debt)

Content:

* [[About]]
* [[Articles]]
* [[Formal Correspondence]]
* [[Development]]
* [[Linking to SVN]]

![osgeo-project.png](home/osgeo-project.png)  <!-- .element height="50%" width="50%" -->

## Wiki Tips and Instructions

To edit wiki content sign up with GitHub and use the *Edit* and *New Page* buttons at the top of each screen. This will create a fork of the wiki, which is then used to submit a pull request.

For more information:

* https://help.github.com/articles/markdown-basics
* http://github.github.com/github-flavored-markdown/

GitHub wikis are a normal git repository where GitHub draws each page of content. If you wish to clone the repository there is a *Clone this wiki locally* button in the right sidebar.

## Change Control

Change control is managed using quick proposals which are reviewed, discussed and approved by the Project Management Committee. For more information check out our developers guide page: [GeoTools change proposal](http://docs.geotools.org/latest/developer/procedures/proposal.html)

The following [[template]] can be cut and pasted when creating a new proposal:

```Markdown
* Contact: [whoami](https://github.com/whoami
* Tracker: <https://osgeo-org.atlassian.net/browse/GEOT-1234>
* TLDR: one line description
* Branch: <https://github.com/geotools/geotools/tree/matrix>

# Description

_Take a couple paragraphs to describe the change, motivations and link out to any design documents. It is especially important to highlight any customer requirements or deadlines._

    // As a Java Library most proposals will include a code example

_We expect proposals to be used to bounce ideas off the community before you have secured budget for the work. This is your chance to ask for a sanity check, confirm the technical approach and see if you forgot anything (such as documentation or QA requirements). Please present this proposal requirement to your management or customer as a way to reduce risk._

References:

* OGC documents
* design docs
* [geotools-devel email discussion](http://osgeo-org.1560.x6.nabble.com/Replacing-Vecmath-td5185578.html)
* [GeoTools change proposal](http://docs.geotools.org/latest/developer/procedures/proposal.html)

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

_This section is used to make sure your proposal is complete (did you remember documentation?) and has enough paid or volunteer time lined up to be a success. Use initials to indicate volunteer, or :warning: where volunteer is neededs. Proposals that lack resources to be successful are unlikely to be approved._

1. Update implementation
2. Verify with test case
3. Remove deprecated code
4. Documentation changes
   * API change make a note [upgrading page](http://docs.geotools.org/latest/userguide/welcome/upgrade.html).
   * Update the user guide with code example

# API Change

Before:

    import org.geotools.filter.Filter;
    public void exampleMethod( DataStore store, Filter filter){
        FeatureCollection collection = store.getFeatures( filter )
         ...   
    }

After:

    import org.opengis.filter.Filter;
    public void exampleMethod( Source source, Filter filter){
        Collection collection = source.content( filter )
        ...   
    }

```