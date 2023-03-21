Now that SimWrapper 2.0 is out the door, we are planning a more rigorous "Road Map" to help users understand what to expect from future releases of the product.

This document is a work in progress.

## Roadmap

- Introduction: set some specific goals for the project (not too many)

  1. Support exploring all standard MATSim and ActivitySim outputs
  2. Publish useful dashboards for any sort of transport simulation data/inputs/outputs
  3. Allow comparison of scenarios as a first-order use case

- Versions: major releases, feature updates, bugfixes

- Upcoming features

- How to contribute


## Notes from various discussions

## 21 Mar 2023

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

## 14 Mar 2023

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
