In GLPI core and plugin development, there are a few expected things that are easy to forget. For example, you may add a new column to a DB table but forget to add a search option so it isn't visible in the search engine. In some other cases, you may start by adding a search option but forget to update the database schema. In some cases, you may not want to have the new field visible in both.

To aide with this, the Audit Tool was added.

It allows you to view a list of all classes with potential issues and review each item before you finalize your changes.
Currently, the Audit Tool will warn you for:
- Search options without a matching database column
- Database columns without a matching search option

Again, it is not required for all search options to have database columns (some are `virtual`), or for all database columns to have search options, but this tool makes it easier to review your classes for potential errors.