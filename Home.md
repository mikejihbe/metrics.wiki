Welcome to the metrics wiki!

## Reporting

The currently recommended way of reporting the metrics to an external system (e.g. Graphite) is to expose the [`reporting/server.js`](/mikejihbe/metrics/blob/master/reporting/server.js) and have a Cron job regularly fetch the metrics and push them to your backend of choice.

**Update**: There is now also [`ScheduledReporter`](https://github.com/mikejihbe/metrics/blob/master/reporting/scheduled-reporter.js), a superclass of reporters that push data to various backends - see f.ex. the [`GraphiteReporter`](https://github.com/mikejihbe/metrics/blob/master/reporting/graphite-reporter.js). (More details in [#29](https://github.com/mikejihbe/metrics/pull/29).)

### InfluxDB

See the package [metrics-influxdb](https://www.npmjs.com/package/metrics-influxdb) that can report metrics' data to InfluxDB.