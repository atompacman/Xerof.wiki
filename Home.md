# QuickNLP-RegressionTool
Documentation for version 1.7.3, last updated on March 26th 2015

## Setup

### Environment variables (Linux)

* **NL_GRAMMAR_ROOT**: The location of the datapack needed by QuickNLP. The RegressionTool only uses this env. var. if regression test parameters `corpus.root` or `corpus.config` are set to `default` or are unspecified. The default regression corpora root directory would then be **NL_GRAMMAR_ROOT**`/regression/engines/corpus` and the default corpus list file would be **NL_GRAMMAR_ROOT**`/regression/engines/corpus/corpus.conf`.

* **NL_GRAMMAR_OUTPUT**: The directory where QuickNLP dumps his stuff. Again, the RegressionTool only uses this env. var. if the regression test parameter `test.output.root` is set to `default` or is unspecified. The default regression test output directory would then be **NL_GRAMMAR_OUTPUT/regression_tests**

* **MEE_HOME**: NMEE root directory.

* **SWISRSDK**: Should be the same than **MEE_HOME**.

* **SWISDK**: NR10 binaries included in NMEE, normally under **SWISRSDK/bin/NR**

* **NRSWISRSDK**: Standalone NR10 root directory. Only needed for evaluation of SSMGram engines (except if test parameter `ssmgram.use_nr` is set to `false`).

* **NRSWISDK**: Standalone NR10 binaries, normally under **NRSWISRSDK/amd64**. Only needed for evaluation of SSMGram engines  (except if test parameter `ssmgram.use_nr` is set to `false`).

* **LD_LIBRARY_PATH**: Should contain **SWISDK**, **SWISRSDK/bin** and Wapiti root directory (for Pipeline engines).

* **PYTHONHOME**: Python root directory.

* **PYTHONPATH**: Should contain **PYTHONHOME**, **PYTHONHOME/Lib/**, **PYTHONHOME/Modules/** and **PYTHONHOME/build/lib.linux-x86_64-2.7**

### Regression test properties
Regression test properties must be written in a file that is passed to the RegressionTool as the only command line flag for main commands `> (main_cmd) -p test.properties`.

* `engine.type`: Engine type to test (Pipeline, SSMGram,...). Must match the quicknlp-engine module's `com.nuance.quicknlp.nlengine.NLEngineType` enum type. Default: `Pipeline`.

* `engine.property.file`: Path to a standard text configuration file containing custom engine properties, which are specified in the quicknlp-commons module, in class `com.nuance.quicknlp.commons.CommonProperties`. Default: `engine.properties` (or default engine properties if the file is missing).

* `ssmgram.use_nr`: Specify which annotator/parser library to use when annotating with an SSMGram engine. If set to false, it will use NMEE (**SWISRSDK**), otherwise it uses NR10 (**NRSWISRSDK**). Default: `true`.

* `test.output.root`: Where regression test results are dumped. Default: **NL_GRAMMAR_OUTPUT**/`regression_tests`/.

* `test.id`: The name of the current test. Test results are stored under `test.output.root`/`test.id`/. The engine model file will be named `(engine.type)-(test.id).engine`. Default: The name of the test property file.

* `test.sampling.training`: The sampling code of the training set. See ???. Default: `100%`.

* `test.sampling.testing`: The sampling code of the test set. See ???. Default: `100%`.

* `test.sampling.seed`: The random seed used to pick samples when sampling codes are not set to 100%. If set to `random`... well the seed will be random. Default: `random`.

* `corpus.root`: The root of a standardized corpus directory tree. See ???. Default: **NL_GRAMMAR_ROOT**`/regression/engines/corpus`.

* `corpus.config`: The list of corpora to process. See ???. Default: **NL_GRAMMAR_ROOT**`/regression/engines/corpus/corpus.conf`.

* `print.graph`: Write fancy graphs all over the place. Default: `true`.
 
* `metrics.showadvancedcf`: Add some advanced canonical scores in the global text file summary. Default: `false`.

* `confidence.threshold`: Thresholds used by the intent FA/CA graph writer tool. See ???. Default: `[0,1,2,...,100]`.