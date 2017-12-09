The GPVMarkupGroup table stores the markup groups created by users.

### Columns
* **GroupID** - The unique identifier for this markup group (not null).  This value is automatically filled by the GPV from the value in the **NextGroupID** column of [GPVMarkupSequence](GPVMarkupSequence) and should not be modified.
* **CategoryID** - The markup category of which this group is a member (not null).  Links to [GPVMarkupCategory](GPVMarkupCategory).
* **DisplayName** - The name of this markup group as defined by the user (not null).
* **CreatedBy** - The name of the user that created this group (not null).  In an unsecured markup category, this is whatever name the use provides.  In a secured markup category, this is the authenticated user name.
* **CreatedByUser** - The display name of the authenticated user that created this group (see _DisplayName_ in [GPVUser](GPVUser)).
* **Locked** - Specifies whether this markup group has been locked for edits by the user, 1 for yes and 0 or for no (not null).
* **DateCreated** - The date when this group was created (not null).
* **DateLastAccessed** - The date when this group was last drawn or edited (not null).
* **Deleted** - Specifies whether this element has been deleted from the GPV, 1 for yes and 0 or for no (not null).
* **Details** - The details of this markup group as defined by the user.
