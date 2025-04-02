# User Stories and GitHub Project Board
Sebastian & Rico
- [ ] Assign dev tasks to a milestone, then you can filter all tasks to complete in sprint This also allows you to see all dev tasks for Sprint 1 in the corresponding tab
- [ ] For M4: Include Issues and Stories for optionals
- [ ] You forgot to decompose and assign attributes (estimates, priority) to S14


# Sprint Planning and Development Tasks
- 

# Class Diagram
Adrian Hauser
- [ ] Harmonize Class Diagrama with REst Specification
- [ ] Wrong usage of composition and aggregation, used in opposite direction: In your diagram User cannot exist without TripProject.
- [ ] Cardinalities incomplete: Can a User have multiple trip projects or only one? (your mockups suggest multiple)
- [ ] But not all private attributes have getters or/and setters => some methods are missing. In some cases, methods do not match attributes.
- [ ] How do you support the Trip schedule feature, Playlist feature and Packing list, which are all mentioned in your user stories?

# Component Diagram
-

# Activity Diagram
- Routes can only exist with pois, routes also get voted out

# Mockups
- To-Do Checklist Elements assigned to users


# Rest Specification
All
- [ ] Very few endpoints require providing an auth token, is this intended? No, implied
- [ ] Only your user table specifies what happens in case of errors (id not found, etc.), also specify this for the other endpoints


