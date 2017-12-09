In most cases the GPV does not directly accesses database tables and views.  Instead, access to tabular data is mediated by stored procedures in the database.  These procedures have well-defined inputs and outputs and hide the complexity of business logic from the GPV.  Be sure you understand the difference between [map and data IDs](Map-and-Data-IDs) before authoring your stored procedures.

<table border="0">
  <tr>
    <td><b>Stored Procedure</b></td>
    <td><b>Input</b></td>
    <td><b>Output</b></td>
  </tr>
  <tr>
    <td><a href="Search-Stored-Procedure">Search</a></td>
    <td></td>
    <td>single result set with one row</td>
  </tr>
  <tr>
    <td><a href="Search-Autocomplete-Stored-Procedure">Search Autocomplete</a></td>
    <td>text</td>
    <td>single result set with multiple rows</td>
  </tr>
  <tr>
    <td><a href="Search-List-Stored-Procedure">Search List</a></td>
    <td></td>
    <td>single result set with multiple rows</td>
  </tr>
  <tr>
    <td><a href="Query-Stored-Procedure">Query</a></td>
    <td><a href="Map-and-Data-IDs">map ID</a> list</td>
    <td>single result set with multiple rows</td>
  </tr>
  <tr>
    <td><a href="Data-Tab-Stored-Procedure">Data Tab</a></td>
    <td><a href="Map-and-Data-IDs">data ID</a></td>
    <td>one or more result sets with multiple rows</td>
  </tr>
  <tr>
    <td><a href="Map-Tip-Stored-Procedure">Map Tip</a></td>
    <td><a href="Map-and-Data-IDs">map ID</a></td>
    <td>single result set with one row</td>
  </tr>
  <tr>
    <td><a href="Identify-Stored-Procedure">Identify</a></td>
    <td><a href="Map-and-Data-IDs">map ID</a></td>
    <td>one or more result sets with multiple rows</td>
  </tr>
  <tr>
    <td><a href="Mailing-Label-Stored-Procedure">Mailing Label</a></td>
    <td><a href="Map-and-Data-IDs">data ID</a> list</td>
    <td>single result set with multiple rows</td>
  </tr>
  <tr>
    <td><a href="Export-Stored-Procedure">Export</a></td>
    <td><a href="Map-and-Data-IDs">data ID</a> list</td>
    <td>single result set with multiple rows</td>
  </tr>
  <tr>
    <td><a href="Target-Parameters-Stored-Procedure">Target Parameters</a></td>
    <td>any</td>
    <td>single result set with one column of <a href="Map-and-Data-IDs">map IDs</a></td>
  </tr>
</table>

### Tips for Stored Procedures
* Some stored procedures take in a text string containing a comma-delimited list of IDs which must be converted to an in-memory table for processing using a [list-to-table conversion function](List-to-Table-Conversion-Function).
* You should [modularize your stored procedures](Modularizing-Stored-Procedures) to improve performance and to eliminate redundant code.
* You can [embed links and images](Embedding-Links-and-Images) in your data tabs.
* [Target parameters](Target-Parameter-Tricks) are surprisingly useful.