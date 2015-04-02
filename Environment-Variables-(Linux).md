* **NL_GRAMMAR_ROOT**: The location of the datapack needed by QuickNLP. The RegressionTool only uses this env. var. if regression test parameters [`corpus.root`](Test properties) or [`corpus.config`](Test properties) are set to `default` or are unspecified. The default regression corpora root directory would then be **NL_GRAMMAR_ROOT**`/regression/engines/corpus` and the default corpus list file would be **NL_GRAMMAR_ROOT**`/regression/engines/corpus/corpus.conf`.

* **NL_GRAMMAR_OUTPUT**: The directory where QuickNLP dumps his stuff. Again, the RegressionTool only uses this env. var. if the regression test parameter [`test.output.root`](Test properties) is set to `default` or is unspecified (USED FOR JUNIT tests). The default regression test output directory would then be **NL_GRAMMAR_OUTPUT/regression_tests**

* **MEE_HOME**: NMEE root directory.

* **SWISRSDK**: Should be the same than **MEE_HOME**.

* **SWISDK**: NR10 binaries included in NMEE, normally under **SWISRSDK/bin/NR**

* **NRSWISRSDK**: Standalone NR10 root directory. Only needed for evaluation of SSMGram engines (except if test parameter [`ssmgram.use_nr`](Test properties) is set to `false`).

* **NRSWISDK**: Standalone NR10 binaries, normally under **NRSWISRSDK/amd64**. Only needed for evaluation of SSMGram engines  (except if test parameter [`ssmgram.use_nr`](Test properties) is set to `false`).

* **LD_LIBRARY_PATH**: Should contain **SWISDK**, **SWISRSDK/bin** and Wapiti root directory (for Pipeline engines).

* **PYTHONHOME**: Python root directory.

* **PYTHONPATH**: Should contain **PYTHONHOME**, **PYTHONHOME/Lib/**, **PYTHONHOME/Modules/** and **PYTHONHOME/build/lib.linux-x86_64-2.7**