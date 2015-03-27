### Main commands
These commands only need [test property files](Test properties) for input argument:
`$> {main_cmd} -p my_properties.prop`

#### **`preprocess`**
For each corpus specified by the [`corpus.config`](Test properties) file, creates an "updated" training and testing project. The tool parses original projects and refreshes their content to make them ready for further testing. Modifications include semantic attachments refreshment and audio recognized literals update. Testing engines without preprocessing may result in bad accuracy for mentions in canonical form or SLM evaluation.

Used properties:
* [`corpus.root`](Test properties)
* [`corpus.config`](Test properties)
* [`corpus.preprocess.targets`](Test properties)

#### **`train`**
For each corpus specified by the [`corpus.config`](Test properties) file, trains a QuickNLP engine of type  [`engine.type`](Test properties) (or a series of engines, if [repetition or iteration sampling features](Sampling codes) are specified by the [`test.sampling.training`](Test properties) property). Custom engines properties (a.k.a. CommonProperties) can be specified by the [`engine.property.file`](Test properties), otherwise, default properties are used. Trained engines are stored under [`test.output.root`](Test properties)`/`[`test.id`](Test properties)`/(language)/(domain)/`[`engine.type`](Test properties)-[`test.id`](Test properties)`.engine`. Some important training information is stored under [`test.output.root`](Test properties)`/`[`test.id`](Test properties)`/ training_results.xml` and should not be altered or else the **`eval`** command may produce unexpected results.

Used properties:
* [`engine.type`](Test properties)
* [`engine.property.file`](Test properties)
* [`test.output.root`](Test properties)
* [`test.id`](Test properties)
* [`test.sampling.training`](Test properties)
* [`test.sampling.seed`](Test properties)
* [`corpus.root`](Test properties)
* [`corpus.config`](Test properties)

#### **`eval`**

Used properties:
* [`engine.type`](Test properties)
* [`engine.property.file`](Test properties)
* [`ssmgram.use_nr`](Test properties)
* [`test.output.root`](Test properties)
* [`test.id`](Test properties)
* [`test.sampling.training`](Test properties)
* [`test.sampling.testing     `](Test properties)
* [`test.sampling.seed`](Test properties)
* [`corpus.root`](Test properties)
* [`corpus.config`](Test properties)
* [`corpus.config`](Test properties)
* [`corpus.config`](Test properties)

print.graph               = true
metrics.showadvancedcf    = true
confidence.threshold	  = default