# Code Organization
## Go Modules
* Site Pages: modules for organizing the website pages according to functionality
  * common: contains code to be shared amongst modules
  * database: lower-level database functionality is contained in this module
  * databaseActions: provides an abstraction layer for interacting with the database module
  * home
  * login
  * pages
  * profile
  * register
  * search
  * templates: contains general templates that are shared amongst modules