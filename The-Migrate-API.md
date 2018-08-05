The migrate API is a perl library that allows executing schema changes against a DBMS. The main component of the API is the migrate **handler** object. The migrate handler has methods that perform changes to a database schema one at a time e.g. adding a column with the `add_column` method. One of the main methods of the migrate handler is the `create_table` method that creates a migrate **table** object that provides the necessary methods to define table columns, references, constraints and indices.

## Migrate Handler

Every migration file will pass two parameteres. The first one `$mh` is `Migrate::Handler` object that allows performing specific schema changes to a database. The following describes the migration handler API:

### add_column(table_name, column_name, type, options = {})

Adds a new `type` column named `column_name` to `table_name`.

The type parameter is a string specifying the migration type, which is one of the following: `string`, `char`, `text`, `integer`, `bigint`, `float`, `decimal`, `numeric`, `datetime`, `time`, `date`, `binary`, `boolean`. You may use a type not in this list as long as it is supported by the specific migrate handle driver plugin.

The `options` options (passed as a hashref) are:

* **limit:** Requests a maximum column length.
* **default:** The column's default value. Use nil for NULL.
* **null:** Allows or disallows NULL values in the column.
* **precision:** Specifies the precision for the `decimal` and `numeric` columns.
* **scale:** Specifies the scale for the `decimal` and `numeric` columns.

**Note:** The precision is the total number of significant digits, and the scale is the number of digits that can be stored following the decimal point. Please be aware of different RDBMS implementations behavior with `decimal` columns.

### add_foreign_key(from_table, to_table, options = {})

Adds a new foreign key. `from_table` is the table with the key column, `to_table` contains the referenced primary key.

The foreign key will be named after the following pattern: `fk_<identifier>`. The `identifier` is generated from the `from_table` and `column`. A custom name can be specified with the `name` option.

**Creating a simple foreign key**
```perl
$mh->add_foreign_key('articles', 'authors');
```
Creates a foreign key for column `author_id` at table `articles` (column must exists) that references column `id` at table `authors`.

**Creating a foreign key on a specific column**
```perl
$mh->add_foreign_key('articles', 'users', { column => 'my_author_id', primary_key => 'lng_id' });
```
Creates a foreign key for column `my_author_id` at table `articles` (column must exists) that references column `lng_id` at table `authors`.

**Creating a cascading foreign key**
```perl
$mh->add_foreign_key('articles', 'authors', { on_delete => 'cascade' });
```

The options hash can include the following keys:

* **column:** The foreign key column name on `from_table`. Defaults to `<singularized_to_table>_id`.
* **primary_key:** The primary key column name on `to_table`. Defaults to `id`.
* **name:** The constraint name. Defaults to `fk_<identifier>`.
* **on_delete:** Action that happens ON DELETE. Valid values are `nullify`, `cascade` and `restrict`.
* **on_update:** Action that happens ON UPDATE. Valid values are `nullify`, `cascade` and `restrict`.

**Note:** The `id` column naming can be customized using the `db/config.pl` file. See the [setup action](https://github.com/juank-pa/Perl-Migrate/blob/master/README.md#the-setup-action).

### add_index(table_name, column_name, options = {})

Adds a new index to the table. `column_name` can be a single string, or an arrayref of strings.

The index will be named after the table and the column name(s), unless you pass the `name` option.

**Creating a simple index**
```perl
add_index(:suppliers, :name)
```

**Creating a unique index**
```perl
add_index(:accounts, [:branch_id, :party_id], unique: true)
```

**Creating a named index**
```perl
add_index(:accounts, [:branch_id, :party_id], unique: true, name: 'by_branch_party')
```

**Creating an index with specific key length**
```perl
add_index(:accounts, :name, name: 'by_name', length: 10)
```

Creating an index with a sort order (desc or asc, asc is the default)
```perl
add_index(:accounts, [:branch_id, :party_id, :surname], order: {branch_id: :desc, party_id: :asc})
```

More options could be added by specific migrate driver plugins.

## Migrate Table

TODO: Provide documentation
