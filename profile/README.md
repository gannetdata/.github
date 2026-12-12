<p align="center">
  <img src="banner.png" alt="Gannet: free, open-source observability for dbt" width="100%">
</p>

<h3 align="center">Know about a failure while dbt is still running. Written in Rust, no Python needed.</h3>

<p align="center">
  <a href="https://discord.gg/N3qVCDHfEw"><img alt="Join our Discord" src="https://img.shields.io/badge/join-Discord-5865F2?logo=discord&logoColor=white"></a>
  <img alt="License: Apache-2.0" src="https://img.shields.io/badge/license-Apache--2.0-blue">
</p>

Gannet reads the results of your dbt runs and tests from your own warehouse and turns them into a report you open
in your browser. It can also tell Slack when a test or model fails.

- **Alerts while dbt runs.** Slack hears about a failed test or model right away, not after the run ends (dbt 1.x and
  dbt 2). New failures can also be sent after the run, once each.
- **Column-level lineage, free.** See which column feeds which (dbt 2).
- **A report on your computer.** Dashboard, test results, lineage, and how long your models and tests take.
- **dbt starts once.** The report asks dbt for everything in one call.
- **One program, written in Rust.** Gannet itself needs no Python.
- **A dbt package** that keeps the results in your own warehouse.

## Where it works

Tried so far: DuckDB and Amazon Redshift (dbt 1.x and dbt 2). BigQuery: the report only. More to come.

## Open source

Gannet is open source under the Apache License 2.0. The code is public:

- [gannet](https://github.com/gannetdata/gannet): the program that makes the report and sends the alerts.
- [dbt-gannet](https://github.com/gannetdata/dbt-gannet): the dbt package that keeps the results in your warehouse.

Start with the [gannet README](https://github.com/gannetdata/gannet#use-it-on-your-dbt-project). Gannet may fail on
setups we have not tried: if it does, please [open an issue](https://github.com/gannetdata/gannet/issues).
