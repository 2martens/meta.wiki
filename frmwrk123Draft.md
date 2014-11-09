This draft covers all feature levels and forms a sensible cluster of bundles. All bundles will use ROLE_* for rights. Since the user and group system is part of the Core, every other bundle can use those extended rights.

Each bundle is structured in three areas (Contents, Feature list and Interfaces). The contents area describes in natural language, what this bundle and what it includes. The feature list, well, lists all the features and finally the interfaces section contains all the ways in which the bundle interfaces with other bundles (e.g package installation plugins, an offered API).

The following is subject to change until a bundle is marked final for the scope of this draft.

# Core Bundle
## Contents
The Core bundle contains all core elements of the platform.

## Feature list
* javascript dependency management
* object type support
    * API to CRUD object type definitions, object types
    * API to check/retrieve object type
* upload support
    * API to upload files
    * API to CRUD upload targets (control how the upload is processed)
* package system
    * API to CRUD of packages
    * API for package servers
    * stability filter
    * validation
    * API to search for new versions
    * uses Composer for retrieving, updating and deleting of the packages
* option system
    * API to save, edit and delete options
    * API to dynamically edit configuration of bundles
    * API to check for options
* user and group system
    * API to CRUD group options
    * implements wrapper for ROLE_* rights
    * more kinds of group options (integer, string, etc.)
    * API to check/retrieve non-boolean options
    * API to assign users to groups
    * API to CRUD groups and users
    * password hashing
    * API for credentials validation
* search system
    * API to CRUD search provider
    * API to CRUD search algorithms
* menu system
    * API to CRUD menu items
    * API to CRUD menus
    * API to retrieve menus and items
    * API to CRUD menu item provider
* feature type system
    * API to check feature type (of package/bundle)
* ACP
    * Bootstrap-based layout
    * FontAwesome
    * user-friendly menu structure
    * access to Core bundle functionality
* style system
    * LESS compiler (lessc.inc.php)
    * compiler
        * style variables are added prior to each compile process
        * mixins are added prior to each compile process
    * provides API to retrieve stylesheet of given style
    * support for CDNs
        * configure a CDN and the link to the stylesheet is changed
    * FontAwesome for icons
        * semantic css classes for icons
    * default semantic css classes based on Bootstrap
    * provides default style that uses default Bootstrap colors
    * each style provides a layout HTML that is inserted into a layout.twig
        * this layout HTML has to contain specific blocks (each empty)
        * it can contain additional blocks (must be documented to allow
          usage by others)

## Interfaces
* every API that is offered by this bundle
* package installation plugins for various systems


# Content Bundle
## Contents
This bundle implements content behaviour, includes a WYSIWYG editor (Redactor), provides standardized API to CRUD contents and associate them with third elements. It makes use of the Core object type system to distinguish different kinds of contents.

It organizes the caching of said contents in a very performant way.

## Feature list
* message parser
* bbcode support
* HTML support
* Redactor (OEM license required)
* versioning
* reverting changes
* support for "parent" structure -> can be used for category (these parent structures can then be used for structuring it further)
* support for series -> a previous and next content (can be used for series of articles in CMS or thread in forum)
* various user rights (e.g. change content after creation, edit 3rd party contents)
* support for different versions (as in same content but different languages)
    * therefore the database ID is unique but the contentID is actually not necessarily unique

## Interfaces
* template that contains all needed components to render WYSIWYG editor
* package installation plugin that allows for new editor features (proxy for Redactor plugins)
* group options
* API for CRUD* content operations (includes versioning, ...)

# Language bundle
## Contents
This bundle implements internationalization support, effectively allowing the creation of multilingual contents. It uses the object type system to associate objects with languages (can be used for contents but also for other things).
The bundle supports both the one language per object philosophy (useful for conversations, threads) and the multiple languages per object philosophy (useful for CMS articles).

## Feature list 
* API to associate objects of any kind with a language
* support for different object types
* API to translate objects automatically to selected language (result depends on philosophy)
    * single language: object is exclusively associated to selected language
    * multiple languages: selected languages is added to the associated languages of object

## Interfaces
* ACP area to add new languages and delete (CAUTION: associations are lost) languages
* API to retrieve objects

# Media bundle

## Contents
This bundle implements media functionality. It provides media provider and an API to add more providers. Each provider (e.g. YouTube) has it's own syntax for source URLs. Furthermore the bundle understands oembed, which is an open standard for media embedding. 

## Feature list
* media provider (oembed and simple share link)

## Interfaces
* package installation plugin to add new media providers
* API to retrieve HTML for given share link/HTML5 include link

# Upload bundle

## Contents
This bundle implements upload functionality. This functionality includes the upload, storage, removal and referencing of (uploaded) files.

## Feature list
* API to upload, store, remove files
* support for "parent" structure (can be used to assign an upload to a content)
* API to assign uploads to users/groups

## Interfaces
* API to retrieve file contents and links
* API to get all files which are associated with a given object
* group rights
* template with all required components for upload
