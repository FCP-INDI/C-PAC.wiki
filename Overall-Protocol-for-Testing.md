Before a new release can occur it must:

* Regression tests must be run using the [benchmark dataset](http://fcp-indi.github.io/docs/user/benchmark.html).
 * Set output directory to '/tdata/CPAC/v`version number with no periods`/output/benchmark.
 * Set working directory to '/tdata/CPAC/v`version number with no periods`/working/benchmark.
 * Set crash directory to '/tdata/CPAC/v`version number with no periods`/crash/benchmark.
 * Set logs directory to '/tdata/CPAC/v`version number with no periods`/logs/benchmark.
 * Save the results for the last regression test for use in the benchmark package.
 * Question: Could we run this in Docker using a modified Dockerfile for the C-PAC BIDS app?
* Unit tests must all pass.
* [GUI testing](https://github.com/FCP-INDI/C-PAC/wiki/Protocol-for-Testing-the-GUI) must be finished with no failures.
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