FILENAME: database_services.py

CLASS: DatabaseService

__init__(self, database_manager)

Initializes the database service.

add_item(self, context, data)

Inserts a new record into the database.

update_item(self, context, item_id, updated_data)

Updates an existing record in the database.

clone_item(self, context, item_id)

Clones an existing record by duplicating its values.

delete_item(self, context, item_id)

Deletes a record from the database.

