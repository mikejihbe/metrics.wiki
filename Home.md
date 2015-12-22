Welcome to the metrics wiki!

## Reporting

The currently recommended way of reporting the metrics to an external system (e.g. Graphite) is to expose the [`reporting/server.js`](/mikejihbe/metrics/blob/master/reporting/server.js) and have a Cron job regularly fetch the metrics and push them to your backend of choice.

### InfluxDB

See the package [metrics-influxdb](https://www.npmjs.com/package/metrics-influxdb) that can report metrics' data to InfluxDB.