# OP Asbuilt Update
This process map has been forked from the Deswik development team.
There have been some slight modifications to the main functions.
Additional functions have also been created to assist with creating, managing and verifying OP surface data.

## Surface Validity and Control
This layer includes some tools that are useful for QA/QC on the data that has been produced.

### Import Control
To put it simply, this button assist with guiding the user to import CSV point data which contains either ground control points (GCPs) or a QA string.
Whichever method the analyst decides to query and verify the integrity of data, points can be imported.

### Drape and Label Control
This tool steps through a short list of processes to check the delta *Z of known locations and their surface counterpart.

Note: _This does not take into account the X and Y delta variances of the data._

It will perform the following:
* Select all entities imported under the parent layer "Control" inclusive of child layers
* Store the *Z value as a variable
* Drape drape the data over surface tessellation ("Surface" layer)
* Store the draped *Z value as a variable
* Perform calculation for delta value (known *Z - draped *Z)
* Restore the original *Z value for the selected point/s
* Label selected points with delta values
