When you create a new table using the [migrate handler](https://github.com/juank-pa/App-DB-Migrate/wiki/The-Migrate-Handler) API [create_table](https://github.com/juank-pa/App-DB-Migrate/wiki/The-Migrate-Handler#create_tabletable_name-options---code) method a `App::DB::Migrate::Table` is passed as parameter to the anonymous function. The following describes the API that this object exposes.

## column(name, type, options = {})

Instantiates a new column for the table. See the migrate handler [add_column](https://github.com/juank-pa/App-DB-Migrate/wiki/The-Migrate-Handler#add_columntable_name-column_name-type-options--) method for available options.

**Examples**

```perl
$th->column('granted', 'boolean', { index => 1 });
```
**Short-hand examples**

Instead of calling column directly, you can also work with the short-hand definitions for the default types. They use the type as the method name instead of as a parameter and allow for multiple columns to be defined in a single statement.

What can be written like this with the regular calls to column:

```perl
$mh->create_table('products', sub {
  my $th = shift;
  $th->column('shop_id',     'integer');
  $th->column('creator_id',  'integer');
  $th->column('item_number', 'string');
  $th->column('name',        'string', { default => 'Untitled' });
  $th->column('value',       'string', { default => 'Untitled' });
  $th->column('created_at',  'datetime');
  $th->column('updated_at',  'datetime');
});
$mh->add_index('products', 'item_number');
```

can also be written as follows using the short-hand:

```perl
$mh->create_table('products', sub {
  my $th = shift;
  $th->integer('shop_id', 'creator_id');
  $th->string('item_number', { index => 1 });
  $th->string('name', 'value', { default => 'Untitled' });
  $th->timestamps();
});
```

There's a short-hand method for each of the type values.

## references(ref_name, options = {});

It will add an appropriately-named `_id` column. Refer to [add_reference](https://github.com/juank-pa/App-DB-Migrate/wiki/The-Migrate-Handler#add_referencetable_name-ref_name-options--) for available hash keys.

What can be written like this:

```perl
$mh->create_table('products', sub {
  my $th = shift;
  $th->integer('category_id');
});
$mh->add_foreign_key('products', 'categories');
$mh->add_index('products', 'category_id', { name => 'index_products_category_id' });
```

Can also be written as follows using references:

```perl
$mh->create_table('products', sub {
  my $th = shift;
  $th->references('category', { index => { name => 'index_products_category_id' }, foreign_key => 1 });
});
```

## timestamps(options = {})

Appends `datetime` columns `created_at` and `updated_at` to the table.

```perl
$th->timestamps({ null => 0 });
```