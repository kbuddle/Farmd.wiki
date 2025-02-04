# 📌 Current Workflow for Adding Parts to Assemblies
1️⃣ Select an Assembly in show_assemblies
TreeView displays the list of assemblies.
Detail Frame (bottom half) displays selected assembly details.
Button: Build Assembly → Opens new build window.

2️⃣ Build Assembly Window Opens (Old Window Disabled)
Top Half: Detail Frame for Selected Assembly

Same data as the previous detail frame, but with different buttons.
Bottom Half: TreeView of Assigned Parts & Assemblies

Displays all existing parts & assemblies already assigned.
Includes Procurement Type, Quantity, etc..
Below the TreeView: Buttons

✅ Add Existing Component → Opens a selection dialog.

✅ Remove Existing Component → Removes an assigned part.

✅ Create New Component (Future) → Placeholder for part creation.
Handling Quantity


📌 Option 1: Allow live editing in the TreeView.

📌 Option 2: Have an Edit Part button for quantity changes.

## Final Steps

✅ Save → Updates the Assemblies_Parts table.
✅ Cancel → Discards changes and closes the build window.


# ❓ Missing or Unclear Functionality

## 1️⃣ Live Editing in TreeView

Can users edit quantities directly in the TreeView, or do we use a separate modal/pop-up?
Will procurement type be displayed? If so, can it be modified or fixed?

## 2️⃣ Adding New Components

Add Existing Component → Does it show only unassigned parts/assemblies?
Create New Component (Future) → Will this open a new part creation form inside the build window or in a separate dialog?

## 3️⃣ Validation and Conflicts

Procurement Type Rules: If a new part is Make, does the assembly type update?
Duplicate Check: If a part is already in the assembly, should we increment quantity or prevent duplicate entries?

## 4️⃣ Save & Database Update

Will changes be stored in memory first and then pushed to the database only on Save?
Should we track what was changed (e.g., list of additions/removals) before updating?