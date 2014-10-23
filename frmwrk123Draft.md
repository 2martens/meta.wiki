This draft covers all feature levels and forms a sensible cluster of bundles. All bundles will use ROLE_* for rights. Higher level bundles (which are full packages already) will also use group options provided by the user and group system.

### Core Bundle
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
    * user-friendly menu structure
    * access to Core bundle functionality