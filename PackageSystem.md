**Cleared for editing**

This page has the goal to collect ideas about the architecture and specific functionality of the package system. In specific it is important to know how a package is structured (e.g. XML files, source files) and how such a package is installed.

IMPORTANT:
Since the actual installation process doesn't have to be locked down early on, it will be left open until a proof of concept can be provided. To finally judge about the final implementation, more intimate knowledge of Symfony, Composer and databases are at hand. 

# Package Structure
Each package is a bundle with a collection of xml files for package information.

```
./<vendor>/<bundle>/
 meta/ (configuration files for installation; only used files)
     database.xml (contains information about the entities and their properties)
     groupOptions.xml (contains information about the used group options, including ROLE_* mappings)
     objectTypes.xml (contains object type information)
     objectTypeDefinitions.xml (contains object type definitions)
     eventListeners.xml (contains information about the used events)
     events.xml (contains information about the provided events)
     templateListeners.xml (contains information about the used template blocks) 
     options.xml (contains information about the provided options)
     usagePolicy.xml (contains information about usage restrictions (only for one project at a time, etc.))
     pip.xml (contains information about package installation plugins)
     package.xml (core package file; specifies package information, requirements, installation and configuration steps)
 <namespace>/.. (contains the source files)
```
Each package is downloaded via Composer.

# Package Installation

## Installation steps

### User

In the following you will see the steps for the installation, starting with downloading the package (user perspective).

1. Download the package (website of creator, package server)
  1. Download it *manually* in the browser, via SSH, FTP, whatever
  2. Download it *automatically* via the ACP
2. Package requirements check (in the ACP-variant this happens already preliminary prior to downloading)
3. Optional packages offer (packages can offer recommended/optional packages, here you can select them for installation)
4. System requirements check (writing permission, database access, etc.)
5. Custom Before Installation step (each package can provide important information prior to installation, a license does NOT belong here)
6. Performing the installation steps defined in package.xml (in that order!!)
7. Persisting installed package in database
8. Fire successful installation event
9. Performing the configuration steps defined in package.xml (in that order!!) 
10. Fire configuration finished event
11. Repeat 5.-9. for all in step 3 selected additional packages
12. Finish installation and show success message to admin
13. Optional: Rate installation experience and give your opinion (will be used to improve the product)

### Technical

1. Download the bundle
2. Install bundle with selected options
3. Call package installation script
4. Executing the package installation plugins
5. Finish the installation
6. Start configuration
7. Perform configuration steps
8. Finish configuration

## Dependency management

Each package defines it's package requirements in it's package.xml file. This information is used during the installation process to show the requirements to the user. Under the hood however, each package is a bundle which contains the source code. These bundles can be easily managed by Composer and there is no reason to not use Composer.

To make Composer usage easy, all packages of the web platform will be submitted to Packagist.

By using Composer for managing the bundles in the background, the package system itself stays relative clean and straightforward. It is however open for confirmation, if this technique would actually work.

## Technical structure of installation process

The installation process contains several areas. The first area contains predefined forms and pages before the actual installation. Next is the installation via Composer which is followed by a phase in which the package installation plugins are executed. Last is a phase which shows predefined forms and pages again.

The middle phase is the interesting phase right now, because of it's modular and dynamic structure. Each of the installation or configuration steps implements exactly one functionality and is independent of any other step. The whole package of course needs multiple steps (most likely) but the steps themselves can usually be swapped around in the order without a functional effect (there might be a performance impact though).

There is one exception: The configuration steps are executed always after the installation steps and can be repeated afterwards (if an error happens after successful installation event). These steps can rely on the installation steps as a total (not one specific though). While the installation steps are generic and available for every package, the configuration steps are entirely package-driven. This has the simple reason that only the package knows, what has to be configured from the start up. The always available options for configuration after installation are seperate from this.

A typical example for a configuration step would be a form to enter the credentials (no password, just access key) for the package server of commercial applications (to access updates from within ACP). Since commercial applications are access-restricted (not everyone can download them, only buyers can), they can't lie on the official package server provided with the web platform itself (would be possible if there are additional user groups for this and upon purchase users are transferred into the group -> too much overhead).

You have already noticed that the installation is dynamic and modular. To handle the installation there is an installation manager that supervises the process and builds the tree. Each installation step forms a node in the installation tree. The nodes are processed from top to bottom and left to right in the tree. There is no user interaction during the installation process (installation steps that is). 
