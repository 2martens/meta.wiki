**Cleared for editing**

This page has the goal to determine how the ACP will work.

# Structure

The ACP serves a specific purpose: to allow administrators to administrate the system. Nothing
more, nothing less. That said, it must provide them with the necessary tools to do so. In
essence there are four areas that are important to an ACP. 

The first one contains all system manipulating actions and information about the system 
(e.g. package management, option system, statistics) and is called System. 
The second main part of an ACP is user management. While actions in the System area are
happening rarely, the user management is more often frequented. Third in the row is the
appearance. That area contains things like menu management or style management. Last but not
least is the content area, which includes all admin-level content management. The creation and
management of forum boards would belong here.

In short these four areas will be provided:

- System
- User Management
- Appearance
- Content

# Extensibility

Beyond these four top categories there is nothing hardcoded. All elements on the lower levels
will be added to the menu structure dynamically with the usage of events.

# Templates

There will be a central ACP template that provides the general structure and some extension
points for inheriting templates. Every ACP template will inherit from it and only overwrite the
documented parts with it's own code. To unify the appearance further, a common library of
blocks will be provided that has to be used.
