# About
SimpleDB is an extension that simplifies any work with the database.


# Classes
In SimpleDB there are 2 main classes:
- Database (abstract)
- SimpleDB (creates queries from user's prompts)

Any class that works with the DB itself, needs to implement all of the methods from Database.

Like, SQLiteDB does exactly that. See that class to get the basic idea on concepts.

# Database instance
## Methods

### Construct
- Arguments: any you like
- Sets fields: `connection`, `simple` (not always)
- Returns: Nothing

Initiates a connection with a DB using any provided arguments, and sets it as a public `connection` variable.

Not required, but can initiate a SimpleDB instance in a `simple` variable.

### Prepare
- Arguments: `$sql` (sql query), `$args` (sql arguments)
- Returns: A prepared query, like an [SQLite3 Statement](https://www.php.net/manual/ru/class.sqlite3stmt.php).

Basically prepares the query to be executing, setting the parameters.

SQL query has `%param%` inserts, which you can replace with arguments itself, by using bindParameter, or just escaping.

### Query
- Arguments: `$sql` (sql query), `$args` (sql arguments), `$getResult` (1 by default, do we need to get result?), `$fetchFirst` (0 by default, tries to return first row if 1)
- Returns: nothing, or an array of rows, or an array (row itself)

Prepares the query, executes it, gets the result if needed, and if needed - catches the first row.

- If there is no need to get the result, or there is no first row that's required - returns null.
- Else - returns an array, or an array of arrays.

### Exec
- Arguments: `$sql` (sql query), `$args` (sql arguments)
- Returns: nothing

Same as query, but without getting any result.

### Columns
- Arguments: `$table (string)`
- Returns: Array of string

Gets the columns of a table, and returns their names in array.
## Example usage:
```php
$db = new SQLiteDB("INDEX.db"); 
$db->exec('DELETE FROM packages WHERE name = %param%', ['phpmailer']);
$db->query('SELECT * FROM packages');
```
# SimpleDB instance
# Methods
### Warning
This will be a brief explanation, if you want to get a better look - check out the source code.

## Methods
### Operation
- Arguments: `$table, $operation = 'SELECT', $field = null, $where = null, $set_fields=null, $order = null, $offset = 0, $limit = 0`
- Returns: Executes Database::query, check that function to get the better understanding

`$where` has all the queries for forming "where field = value" sequence.
Examples of "where":
1) `['key'=> 'value'] // WHERE key = 'value'`
2) `['key'=> ['value', 'LIKE']] // WHERE key LIKE 'value'`

`$set_values` has all the queries for forming "SET field = value" sequence.
Examples of "set_values":
1) `['key'=> 'value'] // SET key = 'value'`

`$order` has all the queries for forming "ORDER BY column DIRECTION" sequence.
Examples of "order":
1) `['column', 'DESC'] // ORDER BY column DESC

`$offset` or `$limit` are just simple integers, representing `OFFSET ?` and `LIMIT ?` attributes.

Combines the arguments that they form a query, which is then executed using Database::query.

### Select, update, delete
An alias of Operation.

### Insert
- Arguments: `$table, $values`
- Returns nothing

Gets the columns from `Database::columns`, and executes an insert query using Database::query.

## Example usage:
```php
$db = new SQLiteDB("INDEX.db"); 
$db->simple->insert('packages', ['simpledb','https://github.com/EverythingPHP/Storage/raw/main/simpleDB.zip','https://github.com/EverythingPHP/Storage/raw/main/simpleDB_meta.php','SimpleDB','An extention that simplifies any work with the database.']);
$db->simple->select('packages', '*');
$db->simple->update('packages', ['desc'=> 'say goodbye!'], ['name' => 'phpmailer']);
$db->simple->select('packages', 'desc', ['name' => 'phpmailer']);
$db->simple->delete('packages', ['name' => 'phpmailer']);
```
