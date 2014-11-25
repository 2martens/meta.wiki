**Cleared for editing**

This page has the goal to collect ideas about the architecture and specific functionality of the package system. In specific it is important to know how a package is structured (e.g. XML files, source files) and how such a package is installed.

IMPORTANT:
Since the actual installation process doesn't have to be locked down early on, it will be left open until a proof of concept can be provided. To finally judge about the final implementation, more intimate knowledge of Symfony, Composer and databases are at hand. 

# Package Structure
There is no classical package structure. A 'package' is basically just an entry in an XML file with some meta information including but not limited to composer-relevant info, description, author info, license.

The system gets this information with a monitored XML file that only contains tested and approved packages.

# Package Installation

## Virtual bundle

The distribution will work as a virtual bundle that requires all installed packages. That way we can use Composer even though it can only handle requirements.

## Installation steps

### User

In the following you will see the steps for the installation (user perspective).

1. Search for package
2. Click on install
3. Package requirements check
4. Download the package
5. Performing the installation
6. Fire successful installation event
7. Finish installation and show success message to admin
8a. Optional packages offer (packages can offer recommended/optional packages, here you can select them for installation)
8b. Optional: Rate installation experience and give your opinion (will be used to improve the product)

### Technical

1. Download the bundle
2. Adding the bundle to the requirements of the virtual bundle
2. Install bundle (composer)
3. Adding the bundle to the AppKernel file
3. Finish the installation

## Dependency management

Each package defines it's package requirements in it's package.xml file. This information is used during the installation process to show the requirements to the user. Under the hood however, each package is a bundle which contains the source code. These bundles can be easily managed by Composer and there is no reason to not use Composer.

To make Composer usage easy, all packages of the web platform will be submitted to Packagist.

By using Composer for managing the bundles in the background, the package system itself stays relative clean and straightforward. It is however open for confirmation, if this technique would actually work.

## Technical structure of installation process

The installation process contains several areas. The first area contains predefined forms and pages before the actual installation. Next is the installation via Composer. Last is a phase which shows predefined forms and pages again.

# Package servers

There will be one official package server that provides an XML file with all approved packages.
To add a package here, a formal addition process will be developed. For this process a package.xml will be used. The information of this file will be added to the package server xml on approval. Admins can search the available packages through the ACP.
