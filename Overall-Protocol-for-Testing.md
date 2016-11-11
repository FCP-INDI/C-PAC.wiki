Before a new release can occur:

* Unit tests must all pass.
* Regression tests must be run using the [benchmark dataset](http://fcp-indi.github.io/docs/user/benchmark.html).
 * Set output directory to '/tdata/CPAC/v`version number with no periods`/output/benchmark.
 * Set working directory to '/tdata/CPAC/v`version number with no periods`/working/benchmark.
 * Set crash directory to '/tdata/CPAC/v`version number with no periods`/crash/benchmark.
 * Set logs directory to '/tdata/CPAC/v`version number with no periods`/logs/benchmark.
 * Save the results for the last regression test for use in the benchmark package.
 * Question: Could we run this in Docker using a modified Dockerfile for the C-PAC BIDS app?'
 * Question: What will be our retention policy for benchmark dataset outputs?  How long do we want to keep outputs from failed runs (up until the bug is fixed? longer in case a fix doesn't work as expected later on?)  How long do we want to keep the outputs from previous versions of C-PAC on the test server?
 * Platforms:
  * AWS : Perform a run on a freshly-formed AMI that tests the AWS functions (i.e., uses data stored in S3 for a participant list, puts data into S3 for outputs).
  * CentOS
  * Ubuntu
  * OS X
 * Particular features to test:
  * Resource allocation
* C-PAC must be run on novel datasets to determine if any anomalies occur with non-benchmark data:
 * Perform a run on:
  * [Rhyme Judgement](https://openfmri.org/dataset/ds000003/)
  * [Serial Scanning](http://fcon_1000.projects.nitrc.org/indi/hbn_ssi/)
  * [Brain Genomics Superstruct Project](http://neuroinformatics.harvard.edu/gsp/)
 * Pipelines should be configured to use the following directories:
  * Output directory : '/tdata/CPAC/v`version number with no periods`/output/`dataset name`.
  * Working directory : '/tdata/CPAC/v`version number with no periods`/working/`dataset name`.
  * Crash directory : '/tdata/CPAC/v`version number with no periods`/crash/`dataset name`.
  * Logs directory : '/tdata/CPAC/v`version number with no periods`/logs/`dataset name`.
* [GUI testing](https://github.com/FCP-INDI/C-PAC/wiki/Protocol-for-Testing-the-GUI) must be finished with no failures.
* All issues in the tracker must be iterated through and tested to ensure that they have been fixed.
* Perform a fresh installation.
 * Platforms:
  * Ubuntu
  * CentOS
  * OS X