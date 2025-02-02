<html>
<body>
<!--StartFragment--><html><head></head><body><h1><strong>Forms Structure and Scope</strong></h1>
<h2><strong>1. Overview</strong></h2>
<p>This document defines the required <strong>forms</strong> for managing Parts, Assemblies, Suppliers, and Drawings within the application. The approach ensures <strong>reusability</strong> and <strong>modularity</strong> to minimize duplication across different data contexts.</p>
<p>The system will support:</p>
<ul>
<li><strong>Consistent form structures</strong> for different entity types.</li>
<li><strong>Efficient data entry, viewing, and editing workflows.</strong></li>
<li><strong>A flexible design</strong> that accommodates growth and changes.</li>
</ul>
<hr>
<h2><strong>2. Core Form Types</strong></h2>
<p>The following form types cover all application workflows:</p>

Form Type | Description | Usage Context
-- | -- | --
Datasheet Form | Displays only a table of records. | Parts List, Suppliers List, Assemblies List
Datasheet_Detail Form | Top section: Datasheet (table view), Bottom section: Card Frame (detailed view & editing). | Parts Management, Supplier-Part Links, Assembly Management
Detail Form | A full-screen Card Frame displaying all entity details. | Editing Parts, Editing Drawings, Editing Assemblies
Builder Form | Top section: Selected Entity Details (Card Frame). Bottom section: Datasheet for selecting multiple child records. | Assigning Parts to Assemblies, Assigning Parts to Suppliers, Assigning Suppliers to Parts


<hr>
<h2><strong>5. Next Steps</strong></h2>
<ul>
<li><strong>Implement the form layouts and structures.</strong></li>
<li><strong>Develop UI to support part, drawing, and assembly selection.</strong></li>
<li><strong>Finalize commit and rollback logic for edits.</strong></li>
</ul>
<hr>
<h2><strong>6. Summary of Benefits</strong></h2>
<p>✅ <strong>Reusability</strong> – Standardized form types reduce redundancy.
✅ <strong>Flexible UI</strong> – Supports easy filtering, sorting, and selection popups.
✅ <strong>Rollback &amp; Cloning</strong> – Ensures safe editing workflows.
✅ <strong>Parent-Child Handling</strong> – Builder forms simplify entity linking.</p>
<hr>
<h2><strong>7. Final Review Points</strong></h2>
<ul>
<li><strong>Are all form types correctly defined?</strong></li>
<li><strong>Is the UI interaction model clear?</strong></li>
<li><strong>Any missing features before implementation?</strong></li>
</ul>
<p>🚀 <strong>This document is now ready for GitHub Wiki integration!</strong></p></body></html><!--EndFragment-->
</body>
</html>