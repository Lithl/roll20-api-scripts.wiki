The **JSQL** API Script creates an interface to treat Roll20's `state` object like a SQL database. The specification for this "database" is based on [SQLite](https://www.sqlite.org/lang.html), although not *everything* from SQLite is implemented, and some features from SQLite are implemented slightly differently.

JSQL creates the following objects in the global scope:

* `bshields.jsql`
* `jsql` (only if no variable or function `jsql` exists); this is equal to `bshields.jsql.sql`
* `$` (only if no variable or function `$` exists); this is similar to `bshields.jsql.sql`

`bshields.jsql` should only be necessary for consumer code if `jsql` and `$` are both defined by other scripts. The meat of the script's consumer-oriented functions can be found in `bshields.jsql.sql`, and both `jsql` and `$` provide access to those functions.