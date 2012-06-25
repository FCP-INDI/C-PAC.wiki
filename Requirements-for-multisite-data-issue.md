**Description**
Currently CPAC Works on single site with any organisation structure. The requirement is to make CPAC run on different sites with any organisation structure. The challenge here is to manage different and inconsistent organisation structures.

**Details**
Here are few example of data organisation structure that we have seen so far

``site -> subjects -> session_1 -> anat_1 ->anat.nii.gz, Rest_1 ->rest.nii.gz``
``site -> subjects -> session_1 -> anat_1 ->anat.nni.gz, rest_1 ->rest.nii.gz, rest_2 -> rest2.nii.gz``
``site -> session_1 -> subjects -> anat-> anat.nii.gz, func-> rest.nii.gz , session_2 -> subjects -> anat-> anat.nii.gz, func-> rest.nii.gz, _**session_3 **_->subjects -> anat-> anat.nii.gz, func-> rest.nii.gz``