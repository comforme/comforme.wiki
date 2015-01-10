# Code Organization
## Go Modules
* Site Pages: modules for organizing the website pages according to functionality
  * _common_: contains code to be shared amongst modules
  * _database_: lower-level database functionality is contained in this module
  * _databaseActions_: provides an abstraction layer for interacting with the database module
  * _home_
  * _login_
  * _pages_
  * _profile_
  * _register_
  * _search_
  * _templates_: contains general templates that are shared amongst modules