# Workflow: Adding a Part to an Assembly
This process ensures that only unassigned parts can be added, that quantities are valid, and that procurement type updates automatically.

## 📌 Step 1: Open the Build Assembly Window
Navigate to the Show Assemblies page.
Select an assembly from the TreeView at the top.
Click the "Build Assembly" button.
A new Build Assembly window opens, with:
The Assembly Detail Frame at the top.
A TreeView listing assigned parts in the lower half.
Buttons for managing parts.

## 📌 Step 2: Click "Add Existing Component"
Click the "Add Existing Component" button below the parts list.
The Add Component window opens, displaying:
A list of unassigned parts for the selected assembly.
A field to enter the quantity (default = 1.00).

## 📌 Step 3: Select a Part & Enter Quantity
Select a part from the list.
Enter the desired quantity (must be a positive decimal, e.g., 1.00, 2.50).
Click "Add Selected" to assign the part to the assembly.

## 📌 Step 4: Validate & Update the Database
The system checks:
Part is not already assigned (prevents duplicates).
Quantity is valid (positive decimal, not zero).
The part is added to the Assemblies_Parts table with the specified quantity.
The procurement type auto-updates:
Defaults to Purchased.
If any subcomponent is Make, the assembly changes to Hybrid.
If all subcomponents are Make, the assembly becomes Make.

## 📌 Step 5: Refresh UI
The Build Assembly window refreshes to display the new part.
The part is removed from the available components list to prevent duplicate additions.

## 📌 Step 6: Save or Continue Editing
The user can:
Edit quantities directly in the TreeView.
Click "Edit Component" to modify a part’s quantity.
Click "Remove Component" to delete an assigned part.
Click "Save" to commit all changes permanently.
🔹 Key Features
✅ Ensures parts are only assigned once per assembly.
✅ Supports decimal quantities, preventing zero/negative values.
✅ Automatically updates procurement type.
✅ Real-time UI refresh after modifications.