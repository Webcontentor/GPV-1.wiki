The GPVApplicationPrintTemplate table links printable maps to applications.  It is only necessary to link those printable maps that are not flagged as _AlwaysAvailable_ in [GPVPrintTemplate](GPVPrintTemplate).

### Columns
* **ApplicationID** - The ID of the application (not null).  Links to [GPVApplication](GPVApplication).
* **TemplateID** - The ID of the print template (not null).  Links to [GPVPrintTemplate](GPVPrintTemplate).