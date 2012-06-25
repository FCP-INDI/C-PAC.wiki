**Description**
Currently CPAC works on single site with organisation structure having multiple subject and sessions.There can be multiple sessions and subjects inside them or multiple subjets with sessions inside them. The requirement here is to make CPAC run on different sites with any organisation structure. The challenge here is to manage different and inconsistent organisation structures that different sites have.

**Details**
Here are few example of data organisation structure that we have seen so far

Each subject with one session and one sub session for anat and rest
``site -> subjects -> session_1 -> anat_1 ->anat.nii.gz, Rest_1 ->rest.nii.gz``


Multiple sub-sessions inside each session for every subject. For example multiple rest sub sessions inside every session.
``site -> subjects -> session_1 -> anat_1 ->anat.nni.gz, rest_1 ->rest.nii.gz, rest_2 -> rest2.nii.gz``

Sessions before subjects. 
``site -> session_1 -> subjects -> anat-> anat.nii.gz, func-> rest.nii.gz , session_2 -> subjects -> anat-> anat.nii.gz, func-> rest.nii.gz, _session_3_ ->subjects -> anat-> anat.nii.gz, func-> rest.nii.gz``



