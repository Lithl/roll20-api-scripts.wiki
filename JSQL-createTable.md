# JSQL/createTable
    createTable(tableName[, options])

JSQL query used to create a new table in the database.

## Parameters
### `tableName`
The name of the table to create. `createTable` will throw an error if `tableName` is an empty string or ends with a period.

If the name contains a space, everything after the last space will be ignored.

If the name contains a period, everything before the last period (which is also before the last space) will be used to choose the schema to store the table in. If the name does not contain a period, the default schema will be used.

The name "triggers" is reserved, and may not be used for the table.

### `options` _(optional)_
_See [[options|JSQL/options]] for additional information._

Options for modifying the behavior of the `createTable` query.
* `createTableIfNotExists`: (default: `true`) if the named table already exists and this option is `false`, the query will throw an error.
* `ifNotExists`: alias for `createTableIfNotExists`
* `useTransaction`: (default: `null`) if set to a `Transaction` object, executing the query will add the query to the transaction's queue instead of actually executing it.
* Any options used by the chained methods, below.

## Returns
The `createTable` function returns a `CreateTable` object, which is a subclass of `cls.QueryBuilder`. This object has the following functions you can use to build your query:

### field(name, typeHandler[, autoincrement[, options]])
Adds a column to the table that will be created.

`name` must be a non-empty string.

`typeHandler` must be a registered type handler, either the actual function for the handler, or the string used to register it with `cls.registerTypeHandler`. `Number` ("number"), `String` ("string"), `Boolean` ("boolean"), `Object` ("object"), and `Date` ("date") are registered automatically by the JSQL script.

`autoincrement` is optional, and should be a boolean value. If `typeHandler` is not either `Number` or the string "number", `autoincrement` will be `false`, even if you pass the value `true`. When inserting a new record, if you do not specify a value for an autoincrement column (or specify `null`, `0`, or a negative value), the value used will be one greater than the last inserted value for that column.

If a table contains any autoincrement columns, the first such column will be used for each record's row ID, used for update and delete operations. Because of this, it is strongly recommended that you do _not_ specify the value of autoincrement columns when inserting rows, as that could cause duplicate row IDs, which could cause logical errors in future insert or update operations.

`options` allows modifying the behavior of `field`.
* `typeHandlers`: (default: `[]`) an array of additional type handlers. You can use this to include custom types without calling `cls.registerTypeHandler`, but the register function is recommended.
* `autoincrementStartValue`: (default: `1`) the value to use for this column in the first record inserted.

### fields(fields[, options])
Adds multiple columns (in an arbitrary order) to the table that will be created.

`fields` must be an object with field names as keys and type handlers as values. This function simply iterates over all key:value pairs in `fields` and calls `field`.

None of the fields specified with this function will be autoincrement.

### execute([options])
Performs the table creation operation.

`options.createTableIfNotExists` or `options.ifNotExists` and `options.useTransaction` can override the same options specified in `createTable` and `cls.DefaultOptions.createTableIfNotExists`.

This function will return `true` if the table is created successfully. If `options.createTableIfNotExists` is `true` and the table already exists, this function will return `false`. If `options.createTableIfNotExists` is `false` and the table already exists, this function will throw an error.