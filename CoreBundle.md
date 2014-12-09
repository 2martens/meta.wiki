**Cleared for editing**

The goal of this page is to collect the 3rdParty dependencies of the Core Bundle and to define the public API. We will use a table for the dependencies.

# Dependencies

| Composer package | Version/Branch | Environment |
| ---------------- | -------------- | ----------- |
| symfony/symfony | ~2.6 | prod |
| twig/twig | ~1.12 | prod |
| php | >=5.5 | prod |
| doctrine/common | ~2.2 | prod |
| psr/log | ~1.0 | prod |
| friendsofsymfony/user-bundle | ~1.3 | prod |
| doctrine/data-fixtures | ~1.0| dev |
| doctrine/orm | ~2.4 | dev |
| doctrine/mongodb-odm | dev-master | dev |
| phpunit/phpunit | ~4.3 | dev |
| squizlabs/php_codesniffer | ~2.0 | dev |
| phpmd/phpmd | ~2.1 | dev |


# Public API

Since the Core Bundle is rather huge, the definition will be split up into logical separate
peaces that only communicate via public API without making any assumptions about the other end
whatsoever.

## User and group system

| Class name | Description |
| ---------- | ----------- |
| User | User model |
| Group | Group model |
| GroupOption | GroupOption model |
| GroupManager | Manages the groups and group options |
