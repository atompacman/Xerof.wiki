Here is a list of examples of sampling code that you can use when specifying regression test properties [`test.sampling.training`](Test properties) or [`test.sampling.testing`](Test properties).

##### `50%`
This simply select at random half of the training **utterances** (a sample can have a "count" that is higher than one, so it counts as many utterances).

##### `1000#`
Selects 1000 utterances among the project (or all utterances if there are less than 1000).

##### `2x100%`
