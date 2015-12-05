### Stack
Currently, `ooni-api` is based on [strongloop](https://strongloop.com/) - an API framework for node.js.

### Models
Which models do we need to drive the front-end?

* `Test` (provides high-level information about a `Test` (e.g. name, version, description, URL to associated test-spec))
* `Metric` (represents a single measurement from a given ooni-probe within a given `Test`)
* `Country` (provides high-level information about a `Country` (e.g. ISO alpha 2/3 code, name))
* `Software` (provides information about which software was used to generate a given `Metric` (i.e. ooni-probe v.xxx))
* `Summary` (a non-persistent object indicating a simple summary statistic (e.g. number of tests that have passed/failed))

### Relationships
If we opt to use `Metric` as the most granular form of data within the `ooni-api` database, then we can assume that we will need the following relationships:
* A 1-1 relationship between `Metric` and `Country` (i.e. this `Metric` was derived from measurements from this `Country`)
* A 1-1 relationship between `Metric` and `Test` (i.e. this `Metric` was generated using this `Test`
* A 1-1 relationship between `Metric` and `Software` (i.e. this `Metric` was derived using this `Software`)

### Required functionality
In addition to `READ` privileges on {`Test`, `Metric`, `Country`, `Software`} it should be possible to filter, and retrieve `Metrics` and `Summaries` as follows:
- All `Metrics` from a given `Country`
- All `Metrics` from a given `Country` where the result is anomalous
- All `Metrics` from a given `Country` where the test is marked as a failure
- A `Summary` of each of the above queries