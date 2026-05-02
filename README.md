User Management: Developer Guide & UI Spec
1. What are we building?
This screen is our central hub for handling user accounts. The goal is a clean, "no-nonsense" experience where an admin can quickly see who’s active, hunt down specific users via filters, and jump straight into editing or creating without losing context.

2. First Contact (The Initial View)
When the page first loads, we want it ready for action:

The List: Automatically fetch and display the user database.

Default Filter: The "Hide Disabled User" toggle starts ON. We want to focus on active users first.

Fresh Start: The form on the right defaults to "New User" mode—empty and waiting for input.

3. How It Works (The Interaction)
The Smart Toolbar
"New User" Button: A quick reset. It wipes the form, changes the title back to "New User," and puts the cursor right in the Username field.

"Save User" Button: The heavy lifter. It should validate the data first (especially the email format) before hitting the API. If everything’s good, it saves, refreshes the list, and gives the user a quick "Success" nod.

The User Table (The Source of Truth)
Finding People: Every column is interactive. You can sort them or use the "funnel" icon to filter. It needs to feel snappy—if I’m looking for "Admin," I should see it as I type.

Selection Logic: Clicking a row is the trigger for editing. As soon as a row is selected, it highlights, and the form on the right instantly populates with that user's data. The form title should change to "Edit User: [Username]" so the context is clear.

The Management Form
Basic Info: Standard inputs for the essentials.

User Roles: This is a multi-select dropdown. A user can be just a Guest or a mix like Admin + SuperAdmin.

The "Enabled" Toggle: A simple checkbox to flick someone's access on or off.

4. Behind the Scenes (Technical Bits)
The Layout: We’re using a split-pane approach. It should feel balanced on a monitor but stack vertically if someone’s checking it on a smaller screen.

The API Handshake:

-GET to pull the list.

-POST for the new joins.

-PUT for the updates.
