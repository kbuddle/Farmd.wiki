The database folder contains several classes and functions that handle various database operations, including transactions, queries, and utility functions. Here is an overview of the key classes and functions:

### 

database_services.py


#### 

DatabaseService


- **Description**: Handles database transactions and queries for CRUD operations.
- **Methods**:
  - 

__init__(self, database_manager)

: Initializes the database service.
  - 

add_item(self, context, data)

: Inserts a new record into the database.
  - 

update_item(self, context, item_id, updated_data)

: Updates an existing record in the database.
  - 

clone_item(self, context, item_id)

: Clones an existing record by duplicating its values.
  - 

delete_item(self, context, item_id)

: Deletes a record from the database.
  - 

fetch_all(self, context)

: Fetches all records from the database.
  - 

get_primary_key(self, context)

: Retrieves the primary key column for a given table context.

### 

database_transaction.py


#### 

DatabaseTransactionManager


- **Description**: Handles database transactions while ensuring connection tracking.
- **Methods**:
  - 

__init__(self, db_path=DATABASE_PATH)

: Initializes the transaction manager with the database path.
  - 

get_connection(self)

: Returns the active database connection.
  - 

get_cursor(self)

: Returns the active database cursor.
  - 

open_connection(self)

: Opens a new database connection if not already opened.
  - 

begin_transaction(self)

: Begins a database transaction.
  - 

commit_transaction(self)

: Commits the current transaction.
  - 

rollback_transaction(self)

: Rolls back the current transaction.
  - 

close(self)

: Closes the database transaction and ensures cleanup.
  - 

close_all_connections(self)

: Closes all active database connections.

### 

query_generator.py


#### 

QueryGenerator


- **Description**: Generates SQL queries dynamically based on column definitions and context (e.g., Suppliers, Assemblies).
- **Methods**:
  - 

__init__(self, context_name, database_manager, debug=False)

: Initializes the QueryGenerator with the context name and retrieves column definitions.
  - 

generate_fetch_query(self)

: Generates a SQL SELECT query.
  - 

generate_insert_query(self)

: Generates a SQL INSERT query.
  - 

generate_update_query(self)

: Generates a SQL UPDATE query.
  - 

generate_delete_query(self)

: Generates a SQL DELETE query.
  - 

generate_sort_query(self, base_query, sort_column, sort_direction)

: Generates a SQL query for sorting.
  - 

get_all_queries(self)

: Returns all generated queries.

### 

database_manager.py


#### 

DatabaseManager


- **Description**: Manages all database operations (CRUD) in an OOP approach.
- **Methods**:
  - 

__init__(self, db_path=DATABASE_PATH)

: Initializes the database manager with a connection and executor.
  - 

get_primary_key(context)

: Retrieves the primary key column for a given table context.
  - 

get_connection(self)

: Returns the active database connection.
  - 

get_cursor(self)

: Returns the active database cursor.
  - 

add_item(self, context, data)

: Inserts a new item into the database.
  - 

update_item(self, context, data)

: Updates an existing item in the database.
  - 

delete_item(self, context, item_id)

: Deletes an item from the database.
  - 

get_query_generator(context_name)

: Returns a QueryGenerator instance for the given context.

### 

utils.py


#### 

DatabaseUtils


- **Description**: Contains general database-related utility functions.
- **Methods**:
  - 

__init__(self, db_manager)

: Accepts a single instance of db_manager to ensure consistency.
  - 

get_assembly_image(self, assembly_id)

: Retrieves the image path for a given assembly.
  - 

get_entity_details(self, entity_id, entity_type)

: Fetches details of an entity (Assembly, Part, or Supplier).
  - 

connection_debugger(func)

: Decorator for debugging connection-related functions.
  - 

undo_last_action(self, table, fetch_query)

: Rolls back the last action and refreshes the table.
  - 

backup_database()

: Creates a timestamped backup of the database.
  - 

prepare_update_params(columns, form_data)

: Prepares parameters for updating a record.
  - 

insert_item_in_db(db_query_executor, context, columns, form_data, insert_query, debug=False)

: Inserts a cloned item into the database.

### 

operations.py


#### 

DatabaseOperations


- **Description**: Handles all database transactions (CRUD operations).
- **Methods**:
  - 

__init__(self, db_path=DATABASE_PATH)

: Initializes the database operations with the database path.
  - 

_connect(self)

: Creates a database connection.
  - 

fetch_all(self, table_name)

: Fetches all items from the table.
  - 

add_item(self, table_name, data)

: Inserts an item into the specified table.
  - 

update_item(self, table_name, item_id, data)

: Updates an item in the database.
  - 

clone_item(self, table_name, item_id)

: Clones an existing item in the database.
  - 

delete_item(self, table_name, item_id)

: Deletes an item from the database.

### 

assembly_parts_fetcher.py


#### `AssemblyPartsFetcher`
- **Description**: Fetches available parts and assemblies that are not assigned to a given assembly.
- **Methods**:
  - 

__init__(self, db_manager)

: Initializes the AssemblyPartsFetcher with a database connection.
  - 

fetch_available_items(self, assembly_id)

: Fetches available items for a given assembly.

These classes and functions collectively manage the database interactions, ensuring that CRUD operations, transactions, and utility functions are handled efficiently and consistently across the application.