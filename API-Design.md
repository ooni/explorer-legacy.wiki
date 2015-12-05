### Stack
Currently, `ooni-api` is based on [strongloop](https://strongloop.com/) - an API framework for node.js.

### Models
The models that I have come up with lend themselves to star schemas, that is, there is a single normalized fact table, and several denormalized dimension tables linked to the fact table via foreign keys - a design (very) commonly used in data warehousing applications - this design proposal is strongly related to [issue #4](https://github.com/TheTorProject/ooni-api/issues/4)

Since we will (very) likely need to use a table for each test (i.e. a table for `bridge_reachability` and another for `http_connect`) - there will be a fact table per test. 

Which models do we need to drive the front-end?

* `Test` (provides high-level information about a `Test` (e.g. name, version, description, URL to associated test-spec))
* `Metric` (represents a single measurement from a given ooni-probe within a given `Test`)
* `Country` (provides high-level information about a `Country` (e.g. ISO alpha 2/3 code, name))
* `Software` (provides information about which software was used to generate a given `Metric` (i.e. ooni-probe v.xxx))
* `Summary` (a non-persistent object indicating a simple summary statistic (e.g. number of tests that have passed/failed))

Which models would be nice to have?

* `Date` (represents a calendar `Date` (i.e. year, month, day of month, week of year, day of week))
* `Duration` (represents a `Duration` (i.e. `Test` duration in milliseconds, seconds, minutes))

The proposed fields for each model are as follows:

##### Test
* `name` (the name of the `Test`)
* `version` (the version of the `Test`)
* `description` (the description of the `Test` - for use in pages highlighting test results)
* `spec_url` (a link to the test specification associated with this test)

##### Metric
* `input` (the single input supplied to `ooni-probe`)
* `options` (an array of options supplied to `ooni-probe`)
* `probe_asn` (the Autonomous System Number (ASN) associated with the network on which `ooni-probe` was running
* `probe_ip` (the IPv4/IPv6 address associated with the host from which `ooni-probe` was run)
* `data_format_version` (the data format associated with the `Test`)
* `test_start_time` (the start time of the `Test`, represented as a `DateTime` object)
* `test_runtime` (the duration of the `Test` - represented as a double)
* `test_helpers` (an array of test helpers supplied to `ooni-probe`) 
* `test_keys` (an array of keys associated with the `Test`)

Relationships within the `Metric` object:
* 1-1 `Metric` -> `Country` (identifies the `Country` from which a `Test` was run)
* 1-1 `Metric` -> `Test` (identifies the `Test` used to produce a given `Metric`)
* 1-1 `Metric` -> `Software` (identifies the `Software` used to run a given `Test`)

##### Software
* `name` (the name of the `Software` used to generate a given `Test` result (i.e. `ooni-probe`))
* `version` (the version of the `Software`)

##### Country
* `name` (the name of the `Country`)
* `iso_alpha3` (the ISO alpha3 code assigned to this `Country`)
* `iso_alpha2` (the ISO alpha2 code assigned to this `Country`)

##### Summary
* `passed` (indicates the number of passing `Test` results, derived via a `SUM()` query over the `Metric` table)
* `failed` (indicates the number of failed `Test` results, derived via a `SUM()` query over the `Metric` table)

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