# Summary of API changes

* New type `DbValue` is an abstraction over all data types supported by SQLite.
* `exec` (and others) takes a sequence of `DbValue`s, not `string`s. Values are bound using SQLite API instead of quoting by the library.
* The `Row` type is `seq[DbValue]`, not `seq[string]`.
* Functions `getRow`, `getValue` return an `Option` type, not empty `seq` or `string`.


# Things to be done
* Reuse of prepared statements. https://github.com/nim-lang/Nim/issues/9453
* Ultimate goal: other `db_*` modules should be remade in the same way to be consistent.


# Design choices

## Generalize `DbValue`

List of supported data types varies among DBMSs. An extreme example is PostgreSQL, it even has data types for geometric shapes (see [PostgreSQL Data Types]).

* [x] (a) Each of `db_*` module should provide its own `DbValue`.
* [ ] (b) `db_*` modules should reuse the common `DbValue`.

Pros of (a):
* Probably simpler design of a library. Mapping `DbValue` into native DBMS types is straightforward.
* When porting user code from one `db_*` to another, errors can be spotted at a compile-time.

Pros of (b):
* Consistency.
* User code is not dependent on concrete `db_*` implementation.


## Binding

* [x] (a) Parameters should be passed as `varargs[DbValue, dbValue]`.
* [ ] (b) Each parameter should be bound by separate call. See [JDBC example].

Pros of (a):
* Looks like idiomatic Nim code.
* Compatability with old code that uses standard `db_*`.

Pros of (b):
* May be more performant as we don't store parameters in a temporary array.
* Is more flexible.


## Placeholders

### Problems

1. Whereas SQLite and MySQL allow using `?` as a placeholder, PostgreSQL uses `$1`,`$2`, and so on.
2. In addition to `?`, SQLite allows using named parameters (`?1`, `:name`, `@name`, `$name`).

### Choices

* [ ] (a) Use native placeholders.
* [ ] (b) Use `?` everywhere.

and additionally

* [ ] (c) Allow using named parameters.

Pros of (a):
* Free to implement.

Pros of (b):
* Consistency.
* User code is portable across `db_*` modules.

### Prior art

PostgreSQL JDBC driver has a parser that replaces `?, ?, ...` with a `$1, $2, ...`.
* Source: [postgresql-jdbc-42.2.5.src.tar.gz].
  * `pgjdbc/src/main/java/org/postgresql/core/NativeQuery.java`
  * `pgjdbc/src/main/java/org/postgresql/core/Parser.java`


## `getRow`, `getValue`

Shortcuts to select a single row or a single value.
What should happen if there are no rows?

* [ ] (a) They should return an `Option` type.
* [ ] (b) They should throw an exception.
* [ ] (c) Remove `getRow`, `getValue`. User should use regular iterators instead.

Pros of (a) over (b):
* If a user wants an exception, then they can use `.get()`.

<!-- Links -->

[postgresql-jdbc-42.2.5.src.tar.gz]: https://jdbc.postgresql.org/download/postgresql-jdbc-42.2.5.src.tar.gz
[PostgreSQL Data Types]: https://www.postgresql.org/docs/9.5/static/datatype.html
[JDBC example]: https://docs.oracle.com/javase/tutorial/jdbc/basics/prepared.html
