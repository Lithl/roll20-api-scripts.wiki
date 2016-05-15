 dropTable(tableName[, options])

JSQL query used to delete a table from the database.

## Parameters
=== tableName ===
The name of the table to drop. <code>dropTable</code> will throw an error if <code>tableName</code> is an empty string or ends with a period.

If the name contains a space, everything after the last space will be ignored.

If the name contains a period, everything before the last period (which is also before the last space) will be used to choose the schema to find the table in. If the name does not contain a period, the default schema will be used.

The name "triggers" is reserved, and may not be used for the table.

=== options ''(optional)'' ===
''See [[JSQL/options|options]] for additional information.''

Options for modifying the behavior of the <code>dropTable</code> query.
{|
|-
! Property
! Default
! Explanation
|-
| dropTableIfExists
| true
| If the named table doesn't exist and this option is <code>false</code>, the query will throw an error.
|-
| ifExists
||
| Alias for <code>dropTableIfExists</code>
|-
| useTransaction
| null
| If set to a <code>Transaction</code> object, executing the query will add the query to the transaction's queue instead of actually executing it.
|}

== Returns ==
The <code>dropTable</code> function returns a <code>CreateTable</code> object, which is a subclass of <code>cls.QueryBuilder</code>. However, there is nothing to the building of a <code>dropTable</code> query beyond the table name, so only one function is available:

=== <nowiki>execute([options])</nowiki> ===
Performs the table deletion operation.

<code>options.dropTableIfExists</code> (alias <code>ifExists</code>) and <code>options.useTransaction</code> can override the same options specified in [[JSQL/dropTable#options-optional|dropTable]] and <code>cls.DefaultOptions</code>.

This function will return <code>true</code> if the table is dropped successfully. If <code>options.dropTableIfExists</code> is <code>true</code> and the table doesn't exist, this function will return <code>false</code> and take no action. If <code>options.dropTableIfExists</code> is <code>false</code> and the table doesn't exist, this function will throw an error.