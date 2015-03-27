Regression test properties must be written in a file that is passed to the RegressionTool as the only command line flag for main commands `> (main_cmd) -p test.properties`.

* `engine.type`: Engine type to test (Pipeline, SSMGram,...). Must match the quicknlp-engine module's `com.nuance.quicknlp.nlengine.NLEngineType` enum type. Default: `Pipeline`.

* `engine.property.file`: Path to a standard text configuration file containing custom engine properties, which are specified in the quicknlp-commons module, in class `com.nuance.quicknlp.commons.CommonProperties`. Default: `engine.properties` (or default engine properties if the file is missing).

* `ssmgram.use_nr`: Specify which annotator/parser library to use when annotating with an SSMGram engine. If set to false, it will use NMEE ([**SWISRSDK**](Environment variables (Linux))), otherwise it uses NR10 ([**NRSWISRSDK**](Environment variables (Linux))). Default: `true`.

* `test.output.root`: Where regression test results are dumped. Default: [**NL_GRAMMAR_OUTPUT**](Environment variables (Linux))/`regression_tests`/.

* `test.id`: The name of the current test. Test results are stored under `test.output.root`/`test.id`/. The engine model file will be named `(engine.type)-(test.id).engine`. Default: The name of the test property file.

* `test.sampling.training`: The sampling code of the training set. See ???. Default: `100%`.

* `test.sampling.testing`: The sampling code of the test set. See ???. Default: `100%`.

* `test.sampling.seed`: The random seed used to pick samples when sampling codes are not set to 100%. If set to `random`... well the seed will be random. Default: `random`.

* `corpus.root`: The root of a standardized corpus directory tree. See ???. Default: [**NL_GRAMMAR_ROOT**](Environment variables (Linux))`/regression/engines/corpus`.

* `corpus.config`: The list of corpora to process. See ???. Default: [**NL_GRAMMAR_ROOT**](Environment variables (Linux))`/regression/engines/corpus/corpus.conf`.

* `corpus.preprocess.targets`: Default: `none`.

* `print.graph`: Write fancy graphs all over the place. Default: `true`.
 
* `metrics.showadvancedcf`: Add some advanced canonical scores in the global text file summary. Default: `false`.

* `confidence.threshold`: Thresholds used by the intent FA/CA graph writer tool. See ???. Default: `[0,1,2,...,100]`.