**Cleared for editing**

This page has the goal to collect ideas about the architecture and specific functionality of the package system. In specific it is important to know how a package is structured (e.g. XML files, source files) and how such a package is installed.

# Package Structure
```
./
 meta/ (configuration files for installation; only used files)
     database.xml (contains information about the entities and their properties)
     groupOptions.xml (contains information about the used group options, including ROLE_* mappings)
     objectTypes.xml (contains object type information)
     objectTypeDefinitions.xml (contains object type definitions)
     eventListeners.xml (contains information about the used events)
     events.xml (contains information about the provided events)
     options.xml (contains information about the provided options)
     usagePolicy.xml (contains information about usage restrictions (only for one project at a time, etc.))
     pip.xml (contains information about package installation plugins)
 src.tar.gz (compressed source directory: <vendor>/ as the top-level directory)
 package.xml (core package file; specifies package information, requirements, installation and configuration steps)
```
Each package is then compressed into a file named ``<vendor>_<packageIdentifier>_<version>.tar.gz`` which can be used to install or update the package with the package system.

# Package Installation

In the following you will see the steps for the installation, starting with downloading the package file.

1. Download the package archive (website of creator, package server)
  1. Download it *manually* in the browser, via SSH, FTP, whatever
  2. Download it *automatically* via the ACP
2. Requirements check (in the ACP-variant this happens already preliminary prior to downloading)
3. Optional packages offer (packages can offer recommended/optional packages, here you can select them for installation)
4. Custom Before Installation step (each package can provide important information prior to installation, a license does NOT belong here)
5. Performing the installation steps defined in package.xml (in that order!!)
6. Persisting installed package in database
7. Fire successful installation event
8. Performing the configuration steps defined in package.xml (in that order!!) 
9. Fire configuration finished event
10. Repeat 5.-9. for all in step 3 selected additional packages
11. Finish installation and show success message to admin