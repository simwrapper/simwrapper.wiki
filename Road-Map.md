Now that SimWrapper 2.0 is out the door, we are planning a more rigorous "Road Map" to help users understand what to expect from future releases of the product.

This document is a work in progress.

## SimWrapper Roadmap

### 1. Introduction: Project and Goals 

There are many options for visualizing transport microsimulation inputs and outputs. SimWrapper aims to complement those options by providing a fully open-source, web-based solution. 

Project goals:

- Support **exploring** standard MATSim and ActivitySim outputs in an interactive way, whether those files are on a local machine or on server/cloud storage somewhere
- Publish useful **dashboards** locally or on the Internet which collate results into cohesive combinations of useful outputs
- Allow **comparison of scenarios** as a first-order use case

### 2. Versions: major releases, feature updates, bugfixes

SimWrapper uses semantic versioning. Major releases have a new version number 2.x, 3.x, etc; while feature additions get point releases 2.1, 2.2, 2.3, and so on. Bug fixes and minor releases are subpoints, e.g. 2.1.1, 2.1.2, 2.1.3.

We strive to keep things backwards-compatible as much as possible; when configuration APIs are "broken" we will do our best to minimize disruption!

The change log keeps a running tab of all changes released in the project.

### 3. Upcoming features

Features and bugfixes are usually collected into GitHub Milestones before release. Please file issues for bugfixes and to suggest things for future work!

The following features are planned for the near future. Note this is an open-source project and we get things done when they get done... 

- 2.x bugfix release: Version 2 had some regressions compared to release 1; we are trying to iron out the bugs as quickly as possible (see [milestone](https://github.com/simwrapper/simwrapper/milestone/5) )
- Standard MATSim dashboard contrib: There is an R library for producing SimWrapper dashboard from MATSim runs but it is not widely used. This feature will create a Java-based contrib that can be added to standard MATSim configurations without extra languages or post-processing. (see [milestone](https://github.com/simwrapper/simwrapper/milestone/7) )

More to come...


### 4. How to contribute

The best way to contribue is to [file issues](https://github.com/simwrapper/simwrapper/issues) on the main SimWrapper repository. Code contributions also welcome!

## Notes: 21 Mar 2023

Billy is going to do a big bugfixing spree to try and get SW 2.x back into working shape; SFCTA and others have found a lot of bugs in the latest release.

Johanna and Friedrich are getting feedback from SHKs and staff (although lots of people are away on vacation right now).

Feedback so far includes:

### Documentation & Examples

- Documentation is incomplete and in some cases outdated.
- We need better examples
- Confusion about what files can be opened: network files MUST be be `output_network*` etc.

### Filenames

Johanna and I had a discussion about the "filename-based" approach of SimWrapper; this works great for us nerds, but end users are really not used to this. 

- File name **extensions** usually specify what the type of a file is, but that just Does Not Work for us: all matsim outputs end in `.xml.gz` regardless of their content; likewise `.csv` files are CSVs, but what is actually inside them? Coordinates? Etc?
- It might be possible to read the header or first lines of an XML file to augur its content type. Inefficient but better than filename-based? 
- Drag/drop files into the file viewer to trigger this explore-mode? That's how VIA does it, but even VIA doesn't know what a file is until you tell it.

## Notes: 14 Mar 2023

To be addressed in the roadmap:

- Focused feedback from users: VSP internal and external users (SFCTA, SANDAG, WSP, Sydney)
- Improved example data
- Redesign front page (at least) to be more inviting to new users, and more useful for existing users
- "Professionalize" the tool. Now that SW 2.0 is out, we have time to fix some regressions and also address some longstanding shortcomings:
  - new testing framework and test-data for its use
  - improve documentation for beginners instead of just API reference
  - consistency: look at YAMLs "holistically" and try to align everything. Things like filters, column selection, etc, are not 100% consistent and that's really confusing users
  - componentize internal plugins: shapefile viewer especially is enormous and needs refactoring. Unit testing beforehand so we don't have regressions!
- The official MATSim run dashboard: the R script works but no one is using it. Why not, are the summaries not useful, or is the R language the barrier? Could we instead have a simwrapper "contrib" written in Java that does essentially the same thing but is part of a standard (Java) MATSim run?
- Staffing. VSP should consider adding another student assistant to help with the JavaScript front-end code
