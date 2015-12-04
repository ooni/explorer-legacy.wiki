
## UI
*Specific functionality of the UI*
* [ ] Focus on GUI of `http_requests` test [high]
* [ ] Search for a specific report ID and verify whether it is anomalous or not [high]
  * [ ] experiment and control which brings up a code editor visualizer so you can see side by side the two HTML responses. [medium] (future: add html comparison maybe?) 

## Information (Exploring Data)
*Requirements that specify the data actually visible, without specifying how it is displayed or found*
* [ ] View whether your country has anomalous results [high]
* [ ] Which websites have been tested [high]
* [ ] Which websites have anomalous results [high]
* [ ] What type of tests did we run on this website that was indicative of an anomaly that could be a symptom of censorship [high]
* [ ] View countries that have anomalous data (vs. viewing *all* data at the start) [high]
* [ ] View details about each country [high]
* [ ] View tests that have been run within a given timeframe (start, end, specific month, etc) [high]
* [ ] View information about how tests are run [high]
* [ ] Ability to generate reports within a given time frame in JSON/YAML from the web interface [low]
* [ ] Correlate data collected by OONI with data collected from third-party sources (e.g. Privacy International, OpenNet Initiative, M-Lab) [low]

## Information (Specific Test Results)
* [ ] Details about specific test runs [high]
* [ ] Manually inspect reports to find anomalies [high]
* [ ] have an API endpoint to investigate baseline of reports. [low]
* [ ] Ability to discover reports a user generated themselves [low] (see https://github.com/TheTorProject/ooni-probe/issues/438) [low].

## API Endpoints
* [ ] Solid endpoint design
* [ ] Endpoints that serve the data being presented. 

## Information about OONI
* [ ] An example of how we can correlate findings from OONI with real-world incidences of censorship, or network tampering (e.g. correlate results from DNS consistency test with real-world results of DNS tampering) [low] (important that it exists, just not for MVP)
* [ ] High-level overview of each ooni-probe test, and how much data is available per test suite [medium]
* [ ] Number of test failures in each suite over time [medium]
* [ ] Something that explains what a test does. Some form of copy. This is http_requests. What it does, how it does it, something like the OONI spec, but more in layman terms. Link to the spec for devs. [high]