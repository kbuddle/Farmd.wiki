**FILENAME: database_services.py**

## CLASS: `DatabaseService`

### `__init__(self, database_manager)`

#### Description
Initializes the database service and manages database transactions.

### `add_item(self, context, data)`

#### Description
Inserts a new record into the database.

### `update_item(self, context, item_id, updated_data)`

#### Description
Updates an existing record in the database.

### `clone_item(self, context, item_id)`

#### Description
Clones an existing record by duplicating its values.

### `delete_item(self, context, item_id)`

#### Description
Deletes a record from the database.

### `fetch_all(self, context)`

#### Description
Fetches all records from the database.

### `get_primary_key(self, context)`

#### Description
Retrieves the primary key column for a given table context.

---

**FILENAME: database_transaction.py**

## CLASS: `DatabaseTransactionManager`

### `__init__(self, db_path=DATABASE_PATH)`

#### Description
Initializes the transaction manager with the database path.

### `get_connection(self)`

#### Description
Returns the active database connection.

### `get_cursor(self)`

#### Description
Returns the active database cursor.

### `open_connection(self)`

#### Description
Opens a new database connection if not already opened.

### `begin_transaction(self)`

#### Description
Begins a database transaction.

### `commit_transaction(self)`

#### Description
Commits the current transaction.

### `rollback_transaction(self)`

#### Description
Rolls back the current transaction.

### `close(self)`

#### Description
Closes the database transaction and ensures cleanup.

### `close_all_connections(self)`

#### Description
Closes all active database connections.

---

**FILENAME: query_generator.py**

## CLASS: `QueryGenerator`

### `__init__(self, context_name, database_manager, debug=False)`

#### Description
Initializes the `QueryGenerator` with the context name and retrieves column definitions.

### `generate_fetch_query(self)`

#### Description
Generates a SQL `SELECT` query.

### `generate_insert_query(self)`

#### Description
Generates a SQL `INSERT` query.

### `generate_update_query(self)`

#### Description
Generates a SQL `UPDATE` query.

### `generate_delete_query(self)`

#### Description
Generates a SQL `DELETE` query.

### `generate_sort_query(self, base_query, sort_column, sort_direction)`

#### Description
Generates a SQL query for sorting.

### `get_all_queries(self)`

#### Description
Returns all generated queries.

---

**FILENAME: database_manager.py**

## CLASS: `DatabaseManager`

### `__init__(self, db_path=DATABASE_PATH)`

#### Description
Initializes the database manager with a connection and executor.

### `get_primary_key(context)`

#### Description
Retrieves the primary key column for a given table context.

### `get_connection(self)`

#### Description
Returns the active database connection.

### `get_cursor(self)`

#### Description
Returns the active database cursor.

### `add_item(self, context, data)`

#### Description
Inserts a new item into the database.

### `update_item(self, context, data)`

#### Description
Updates an existing item in the database.

### `delete_item(self, context, item_id)`

#### Description
Deletes an item from the database.

### `get_query_generator(context_name)`

#### Description
Returns a `QueryGenerator` instance for the given context.

---

**FILENAME: utils.py**

## CLASS: `DatabaseUtils`

### `__init__(self, db_manager)`

#### Description
Accepts a single instance of `db_manager` to ensure consistency.

### `get_assembly_image(self, assembly_id)`

#### Description
Retrieves the image path for a given assembly.

### `get_entity_details(self, entity_id, entity_type)`

#### Description
Fetches details of an entity (Assembly, Part, or Supplier).

### `connection_debugger(func)`

#### Description
Decorator for debugging connection-related functions.

### `undo_last_action(self, table, fetch_query)`

#### Description
Rolls back the last action and refreshes the table.

### `backup_database()`

#### Description
Creates a timestamped backup of the database.

---

