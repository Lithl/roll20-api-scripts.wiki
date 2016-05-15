# JSQL
The **JSQL** API Script creates an interface to treat Roll20's `state` object like a SQL database. The specification for this "database" is based on [SQLite](https://www.sqlite.org/lang.html), although not _everything_ from SQLite is implemented, and some features from SQLite are implemented slightly differently.

JSQL creates the following objects in the global scope:

* `bshields.jsql`
* `jsql` (only if no variable or function `jsql` exists); this is equal to `bshields.jsql.sql`
* `$` (only if no variable or function `$` exists); this is similar to `bshields.jsql.sql`

`bshields.jsql` should only be necessary for consumer code if `jsql` and `$` are both defined by other scripts. The meat of the script's consumer-oriented functions can be found in `bshields.jsql.sql`, and both `jsql` and `$` provide access to those functions.

## The `jsql` Object
### Functions
#### createTable(tableName[, options])
_See [[createTable|JSQL/createTable]] for more detailed information._

Creates a new table in the database named `tableName`. You may include a schema in the name (eg, `schema.table`); if you do not, the table will be stored in the "default" schema.

`execute` will return `true` if the table was created, or `false` if it was not.

    jsql.createTable('my_table')
        .field('id', Number, true)
        .field('name', String)
        .execute();

#### alterTable(tableName[, options])
_See [[alterTable|JSQL/alterTable]] for more detailed information._

Allows renaming the table itself, as well as adding, removing, or renaming fields and changing the type of fields. Like `createTable`, you can specify the schema of the table you want to use.

`execute` will return `true`.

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
_See [[dropTable|JSQL/dropTable]] for more detailed information._

Deletes a table from the database. Like `createTable`, you can specify the schema of the table you want to use. If the schema has any triggers watching the table, those triggers will be dropped.

`execute` will return `true` if the table was dropped, or `false` if it was not.

    jsql.dropTable('my_table').execute();

#### delete(tableName[, options])
_See [[delete|JSQL/delete]] for more detailed information._

Deletes one or more records from the table. Like `createTable`, you can specify the schema of the table you want to use.

`execute` will return the number of records that were deleted.

    jsql.delete('my_table')
        .where(expression)
        .execute();

#### insert(tableName[, options])
_See [[insert|JSQL/insert]] for more detailed information._

Inserts a record into the table. Like `createTable`, you can specify the schema of the table you want to use.

`execute` will return `1`.

    jsql.insert('my_table')
        .fields({
            name: 'Brian',
            join_date: Date.now()
        }).execute();

#### select([options])
_See [[select|JSQL/select]] for more detailed information._

Selects one or more records from one or more tables. Like `createTable`, you can specify the schema of the table you want to use with `from`. Additionally, you can specify a table alias by either adding it after a space in the first parameter to `from` (eg, `schema.table alias`), or as a second parameter to `from`. Table aliases are required in most situations selecting from multiple tables.

`execute` will return an array of records.

    jsql.select()
        .from('my_table')
        .where(expression)
        .orderBy('name')
        .execute();

#### update(tableName[, options])
_See [[update|JSQL/update]] for more detailed information._

Updates one or more records from the table. Like `createTable`, you can specify the schema of the table you want to use.

`execute` will return the number of records changed.

    jsql.update('my_table')
        .fields({
            name: 'Sarah',
            join_date: Date.now()
        }).where(expression)
        .execute()

#### transaction([options])
_See [[transaction|JSQL/transaction]] for more detailed information._

Creates a `Transaction` object which can be used to execute multiple queries in sequence. This does not offer any real performance gains as in an actual SQL database, but it will guarantee that either all queries will execute without error, or none will execute.

`commit` will return `true`.

    var transaction = jsql.transaction();
    jsql.insert('my_table2', { useTransaction: transaction })
        .sub(jsql.select()
                 .from('my_table1')
                 .where(expression))
        .execute();
    jsql.delete('my_table1', { useTransaction: transaction })
        .where(expression)
        .execute();
    transaction.commit();

#### createTrigger(triggerName, tableName[, options])
_See [[createTrigger|JSQL/createTrigger]] for more detailed information._

Creates a trigger that will fire before, instead of, or after an insert, update, or delete operation of the table. Like `createTable`, you can specify the schema you want to use with the trigger's name. A trigger can only watch a table in the same schema, so if you create `schema_a.my_trigger`, it cannot watch `schema_b.my_table`.

`execute` will return `true` if the trigger was created, or `false` if it was not.

    jsql.createTrigger('my_trigger', 'my_table').beforeDelete().execute();

#### dropTrigger(triggerName[, options])
_See [[dropTrigger|JSQL/dropTrigger]] for more detailed information._

Deletes a trigger that was created by `createTrigger`. Like `createTable`, you can specify the schema you want to use with the trigger's name.

`execute` will return `true` if the trigger was dropped, or `false` if it was not.

    jsql.dropTrigger('my_trigger').execute();

#### expr([expr[, options]])
_See [[expr|JSQL/expr]] for more detailed information._

Creates an expression that can be used in a number of functions.

    var expression = jsql.expr().equals('name', 'Brian');
    jsql.delete('my_table')
        .where(expression)
        .execute();

#### toJSON()
`toJSON` is called automatically by Roll20's `log` function. Normally, it is meant to return a [JavaScript Object Notation](https://en.wikipedia.org/wiki/JSON) representation of the object, however in the case of `jsql` it behaves more like a `toString` function. There is little need for this, but it does allow `log(jsql)` to print somewhat useful information to the log.

### Properties
#### VERSION
Stores the string `JSQL Version ${version}`, where `${version}` is the current version number of the script.

#### cls
Stores a reference to the `cls` object, which contains a number of classes, objects, and functions used internally by the script. The following properties and functions may be of use to client code:

* `DefaultOptions`: stores a set of default options. You can change values in this object in order to avoid repeatedly passing the same options to `jsql` functions. See [[options|JSQL/options]] for more information on query options.
* `registerTypeHandler(type, handler)`: `type` should be a constructor or string. `handler` should be a function which accepts a single parameter and returns a value. You can call `cls.registerTypeHandler` in order to add new recognized types for creating and altering tables. Any values inserted into the table will be passed to the handler function for the type of their column. The types `Number`, `String`, `Boolean`, `Object`, and `Date` are already registered. User-registered types will not persist between game sessions, so calls to this function should be made in `on('ready', ...)`.
* `uuid()`: This will generate a UUID string. The database uses this to uniquely identify records if they do not cointain an autoincrement column, but unique IDs can be useful for a variety of purposes. This is also useful if you want to have a string column which contains UUIDs, or if you want to use `cls.registerTypeHandler` to create a UUID type recognized by the database.
* `evaluate(expr, tables)`: Evaluates an `Expression` object. `tables` must be a function which accepts a parameter in the form of `schema.table` and return a table object. However, if no part of the expression references any table columns, you can simply return a dummy table: `cls.evaluate(expression, () => { fields: [], rows: [] })`
* `deepCopy(source[, maxDepth])`: creates a deep copy of an object. If `maxDepth` is not specified, it will be `256`.
* `JoinBlock.Type`: an enumeration of the various types of joins which can be made for a select query. May be passed to the `join` function in lieu of a string. Values are `Inner`, `Left`, `Right`, `Full`, and `Cross`, which may be used instead of the strings "inner", "left" "right", "full", and "cross" respectively.
* `TriggerEventBlock.When`: an enumeration for triggers. May be passed to the functions `insert`, `update`, and `delete` in lieu of a string. Values are `Before`, `Instead`, and `After`, which may be used instead of the strings "before", "instead" (or "instead of"), and "after" respectively.
* `TriggerEventBlock.Action`: an enumeration for triggers. May be passed to the functions `before`, `instead`, and `after` in lieu of a string. Values are `Insert`, `Update`, and `Delete`, which may be used instead of the strings "insert", "update", and "delete" respectively.

`cls` also has a `toJSON` function which has been written to be used like a `toString` function, just like `jsql.toJSON`.

## The `$` Function
You can call **any** of the functions available to `jsql` as functions of `$`, as well as access the `VERSION` and `cls` properties. The only difference between `jsql` and `$` (other than being two keystrokes shorter) is that you can call `$` like a function. This is equivalent to `jsql.expr` or `$.expr`.

    // these expressions are all equivalent
    jsql.expr().equals('name', 'Brian');
    $.expr().equals('name', 'Brian');
    $().equals('name', 'Brian');