**Description**

Currently CPAC is not capable of handling multiple scans for different sites. The requirement is to build a feature which enables CPAC to handle data organization with multiple rest scans specifically for ABIDE data organization.

**Analysis**

The ABIDE data has multiple scans inside each session for every subject.
Example 

``site -> subjects -> session_1 -> anat_1 ->anat.nii.gz, rest_1 ->rest.nii.gz, rest_2 -> rest.nii.gz``

These scans may vary from site to site. The CPAC should be able to handle that. 

Modification required
* Create an option for user to specify if the pipeline is going to run on multisite or not.
* For multisite user should provide the path to the multisite directory structure in configuration file.
* A single template, both for anatomical and functional files is required.

Example

For the following structure

site-> nyu-> sub01-> session_1->rest_1->rest.nii.gz
(site_name/subject_name/session_name/scan_name/nifti_file)

Configuration

Multisite = True

Sitepath = '/home/data/ABIDE/'

Template = */ %s / * / %s / %s.nii.gz

Template_args = [subjects, scans, file]

User should only provide the subject inclusion and exclusion list. Rest of the arguments should be figured out by the pipeline on its own.




