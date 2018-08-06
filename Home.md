The migrate API is a perl library that allows executing schema changes against a DBMS. The main component of the API is the migrate **handler** object. The migrate handler has methods that perform changes to a database schema one at a time e.g. adding a column with the `add_column` method. One of the main methods of the migrate handler is the `create_table` method that creates a migrate **table** object that provides the necessary methods to define table columns, references, constraints and indices.

* [The Migrate Handler](https://github.com/juank-pa/Perl-Migrate/wiki/The-Migrate-Handler)
* [The Migrate Table](https://github.com/juank-pa/Perl-Migrate/wiki/The-Migrate-Table)
