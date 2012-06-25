**Description**
Currently CPAC is not capable of handling multiple scans for different sites. The requirement is to build a feature which enables CPAC to handle data organization with multiple rest scans specifically to ABIDE data organization.

**Details**

THE ABIDE data has multiple scans inside each session for every subject.
Example 
``site -> subjects -> session_1 -> anat_1 ->anat.nii.gz, rest_1 ->rest.nii.gz, rest_2 -> rest.nii.gz``
These scans may vary from site to site. 
The CPAC should be able to handle that. 




