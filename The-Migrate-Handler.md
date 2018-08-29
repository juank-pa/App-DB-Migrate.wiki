Every migration file will pass two parameteres. The first one `$mh` is `App::DB::Migrate::Handler` object that allows performing specific schema changes to a database. The following describes the migration handler API:

## add_column(table_name, column_name, type, options = {})

Adds a new `type` column named `column_name` to `table_name`.

The type parameter is a string specifying the migration type, which is one of the following: `string`, `char`, `text`, `integer`, `bigint`, `float`, `decimal`, `numeric`, `datetime`, `time`, `date`, `binary`, `boolean`. You may use a type not in this list as long as it is supported by the specific migrate handle driver plugin.

The `options` options (passed as a hashref) are:

* **limit:** Requests a maximum column length.
* **default:** The column's default value. Use nil for NULL.
* **null:** Allows or disallows NULL values in the column.
* **precision:** Specifies the precision for the `decimal` and `numeric` columns.
* **scale:** Specifies the scale for the `decimal` and `numeric` columns.
* **index:** Adds an index to the column. Default value is true. See [add_index](#add_indextable_name-column_name-options--) for more info.

**Note:** The precision is the total number of significant digits, and the scale is the number of digits that can be stored following the decimal point. Please be aware of different RDBMS implementations behavior with `decimal` columns.

## add_foreign_key(from_table, to_table, options = {})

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
Creates a foreign key for column `my_author_id` at table `articles` (column must exists) that references column `lng_id` at table `users`.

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

**Note:** The `id` column naming can be customized using the `db/config.pl` file. See the [setup action](https://github.com/juank-pa/App-DB-Migrate/blob/master/README.md#the-setup-action).

## add_index(table_name, column_name, options = {})

Adds a new index to the table. `column_name` can be a single string, or an arrayref of strings.

The index will be named after the table and the column name(s), unless you pass the `name` option.

**Creating a simple index**
```perl
$mh->add_index('suppliers', 'name');
```

**Creating a unique index**
```perl
$mh->add_index('accounts', ['branch_id', 'party_id'], { unique => 1 });
```

**Creating a named index**
```perl
$mh->add_index('accounts', ['branch_id', 'party_id'], { unique => 1, name => 'by_branch_party' });
```

**Creating an index with a sort order (desc or asc, asc is the default)**
```perl
$mh->add_index('accounts', ['branch_id', 'party_id', 'surname'], { order => { branch_id => 'desc', party_id => 'asc' } });
```

The options hash can include the following keys:

* **unique:** Make the index a unique (no duplicates) index.
* **name:** Overide the default index name.
* **order:** Determines the index order for all columns if a string is passed or for specific columns if a hashref with column/order pairs is passed.
* **using:** Adds a using clause to the index if the DBMS supports it.
* **options:** Adds additional SQL options to the end of the index.

More options could be added by specific migrate driver plugins.

## add_reference(table_name, ref_name, options = {})

Adds a reference. The reference column is an `integer` by default, the `type` option can be used to specify a different type.

The options hash can include the following keys:

* **type:** The reference column type. Defaults to `integer`.
* **index:** Add an appropriate index. Defaults to true. See [add_index](#add_indextable_name-column_name-options--) for usage of this option.
* **foreign_key:** Add an appropriate foreign key constraint. Defaults to false. Additionally, the `foreign_key` options hash can receive a `to_table` key to overwrite the table to which the foreign key points to. By default it will point to a table named after the pluralized ref_name. For additional foreign key options see [add_foreign_key](#add_foreign_keyfrom_table-to_table-options--).

It also supports the same keys as [add_column](#add_columntable_name-column_name-type-options--).

**Create a user_id bigint column**
```perl
$mh->add_reference('products', 'user');
```
**Create a user_id string column**
```perl
$mh->add_reference('products', 'user', { type => 'string' });
```
**Create a supplier_id column with a unique index**
```perl
$mh->add_reference('products', 'supplier', { index => { unique => 1 } });
```
**Create a supplier_id column with a named index**
```perl
$mh->add_reference('products', 'supplier', { index => { name => 'my_supplier_index' } });
```
**Create a supplier_id column and appropriate foreign key**
```perl
$mh->add_reference('products', 'supplier', { foreign_key => 1 });
```
**Create a my_supplier column and a foreign key to the firms table**
```perl
$mh->add_reference('products', 'supplier', { foreign_key => { column => 'my_supplier', to_table => 'firms' } });
```

## add_timestamps(table_name, options = {})
Adds timestamps (`created_at` and `updated_at`) columns to `table_name`. Additional options (like `null`) are forwarded to `add_column`.

```perl
$mh->add_timestamps('suppliers', { null => 0 });
```

## change_column(table_name, column_name, type, options = {})

Changes the column's definition according to the new options. See [add_column](#add_columntable_name-column_name-type-options--) for details of the options you can use.

```perl
$mh->change_column('suppliers', 'name', 'string', { limit => 80 });
$mh->change_column('accounts', 'description', 'text');
```

## create_join_table(table_1, table_2, options = {})
Creates a new join table with the name created using the lexical order of the first two arguments.

```perl
# Creates a table called 'assemblies_parts' with no id.
$mh->create_join_table('assemblies', 'parts');
```

You can pass an options hashref which can include the following keys:

* **table_name:** Sets the table name, overriding the default.
* **column_options:** Any extra options you want appended to the columns definition. See [add_column](#add_columntable_name-column_name-type-options--) for reference.
* **options:** Any extra options you want appended to the table definition.
* **temporary:** Make a temporary table.
* **as:** SQL to use to generate the table. When this option is used, the block is ignored, as are the `id` and `primary_key` options.

Note that `create_join_table` does not create any indices by default. You'll need to use [add_index](#add_indextable_name-column_name-options--) for that.

**Add a backend specific options**

```perl
$mh->create_join_table('assemblies', 'parts', { options => 'ENGINE=InnoDB DEFAULT CHARSET=utf8' });
```

## create_table(table_name, options = {}, CODE)

Creates a new table with the name `table_name`. The options parameter is optional so you can pass the anonymous function in place of the options.

There are two ways to work with `create_table`. You can use the block form with regular or shorthand columns, like this:

**Block form**
```perl
# create_table() passes a App::DB::Migrate::Table object to the block.
$mh->create_table('suppliers', sub {
  my $th = shift;
  $th->column('name', 'string', { limit => 60 });
  # Other fields here
});
```

**Block form, with shorthand**
```perl
# You can also use the column types as method calls, rather than calling the column method.
$mh->create_table('suppliers', sub {
  my $th = shift;
  $th->string('name', { limit => 60 });
  # Other fields here
});
```

The options hash can include the following keys:

* **id:** Whether to automatically add a primary key column. Defaults to true. A string can be used to specify the type of the generated primary key column.
* **primary_key:** The name of the primary key, if one is to be added automatically. Defaults to `id`. If `id` is false, then this option is ignored.
* **options:** Any extra options you want appended to the table definition.
* **temporary:** Make a temporary table.

**Rename the primary key column**
```perl
$mh->create_table('objects', { primary_key => 'guid' }, sub {
  my $th = shift;
  # Other fields here
});
```

**Change the primary key column type**
```perl
$mh->create_table('tags', { id => 'string' }, sub {
  my $th = shift;
  # Other fields here
});
```

**Do not add a primary key column**
```perl
$mh->create_table('categories_suppliers', { id => 0 }, sub {
  my $th = shift;
  # Other fields here
});
```

**Create a temporary table based on a query**
```perl
$mh->create_table('long_query', { temporary => true, as => 'SELECT * FROM orders INNER JOIN line_items ON order_id=orders.id' });
```

For more detail information on how to add columns to a table see the [Migrate Table](https://github.com/juank-pa/App-DB-Migrate/wiki/The-Migrate-Table).

**Note:** The `id` column naming can be customized using the `db/config.pl` file. See the [setup action](https://github.com/juank-pa/App-DB-Migrate/blob/master/README.md#the-setup-action).

## drop_join_table(table_1, table_2)
Drops the join table specified by the given arguments. See [create_join_table](#create_join_tabletable_1-table_2-options--) for details.

## drop_table(table_name)

Drops a table from the database.

## remove_column(table_name, column_name)

Removes the column from the table definition.

```perl
$mh->remove_column('suppliers', 'qualification');
```

## remove_columns(table_name, @column_names)

Removes the given columns from the table definition.

```perl
$mh->remove_columns('suppliers', 'qualification', 'experience');
```

## remove_foreign_key(from_table, options_or_to_table = {})

Removes the given foreign key from the table. Option parameters provided will be used to find the proper foreign key by identifier.

**Removes the accounts foreign key named fk_accounts_branch_id**

```perl
$mh->remove_foreign_key('accounts', 'branches');
```

**Removes the accounts foreign key named fk_accounts_owner_id**

```perl
$mh->remove_foreign_key('accounts', { column => 'owner_id' });
```

**Removes the foreign key named special_fk_name on the accounts table.**

```perl
$mh->remove_foreign_key('accounts', { name => 'special_fk_name' });
```

The options hash accepts the same keys as [add_foreign_key](#add_foreign_keyfrom_table-to_table-options--).

## remove_index(table_name, options_or_column = {})

Removes the given index from the table.

**Removes the index on branch_id in the accounts table if exactly one such index exists.**

```perl
$mh->remove_index('accounts', 'branch_id');
```

**Removes the index on branch_id and party_id in the accounts table if exactly one such index exists.**

```perl
$mh->remove_index('accounts', ['branch_id', 'party_id']);
```

**Removes the index named by_branch_party in the accounts table.**

```perl
$mh->remove_index('accounts', { name => 'by_branch_party' });
```

## remove_reference(table_name, ref_name)

Removes the reference.

```perl
$mh->remove_reference('products', 'user');
```

## remove_timestamps(table_name)

Removes the timestamp columns (`created_at` and `updated_at`) from the table definition.

```perl
$mh->remove_timestamps('suppliers');
```

## rename_column(table_name, column_name, new_column_name)

Renames a column.

```perl
$mh->rename_column('suppliers', 'description', 'name');
```

## rename_index(table_name, old_name, new_name)

Renames an index.

**Rename the index_people_on_last_name index to index_users_on_last_name:**

```perl
$mh->rename_index('people', 'index_people_on_last_name', 'index_users_on_last_name');
```

## rename_table(table_name, new_name)

Renames a table.

```perl
$mh->rename_table('octopuses', 'octopi');
```

