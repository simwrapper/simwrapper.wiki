Now that SimWrapper 2.0 is out the door, we are planning a more rigorous "Road Map" to help users understand what to expect from future releases of the product.

This document is a work in progress.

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
