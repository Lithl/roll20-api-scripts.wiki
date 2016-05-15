The **JSQL** API Script creates an interface to treat Roll20's `state` object like a SQL database. The specification for this "database" is based on [SQLite](https://www.sqlite.org/lang.html), although not _everything_ from SQLite is implemented, and some features from SQLite are implemented slightly differently.

JSQL creates the following objects in the global scope:

* `bshields.jsql`
* `jsql` (only if no variable or function `jsql` exists); this is equal to `bshields.jsql.sql`
* `$` (only if no variable or function `$` exists); this is similar to `bshields.jsql.sql`

`bshields.jsql` should only be necessary for consumer code if `jsql` and `$` are both defined by other scripts. The meat of the script's consumer-oriented functions can be found in `bshields.jsql.sql`, and both `jsql` and `$` provide access to those functions.

## The jsql Object
### Functions
#### createTable(tableName[, options])
_See [[createTable]] for more detailed information._

Creates a new table in the database named `tableName`. You may include a schema in the name; if you do not, the table will be stored in the "default" schema.

    jsql.createTable('my_table')
        .field('id', Number, true)
        .field('my_field', String)
        .execute();

    jsql.createTable('example.people')
        .field('id', Number, true)
        .field('name', String)
        .field('join_date', Date)
        .execute();

#### alterTable(tableName[, options])
_See [[alterTable]] for more detailed information._

Allows renaming the table itself, as well as adding, removing, or renaming fields and changing the type of fields. Like `createTable`, you can specify the schema of the table you want to use.

    jsql.alterTable('my_table')
        .rename('example')
        .field('new_field', Object)
        .drop('old_field')
        .renameField('field1', 'field2')
        .incrementField('id', true)
        .resetFieldIndex('id', 5)
        .changeFieldType('join_date', String)
        .execute();

#### dropTable(tableName[, options])
_See [[dropTable]] for more detailed information._

Deletes a table from the database. Like `createTable`, you can specify the schema of the table you want to use. If the schema has any triggers watching the table, those triggers will be dropped.

    jsql.dropTable('my_table').execute();