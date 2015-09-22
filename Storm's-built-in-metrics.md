To report Storm's built-in metrics using the storm-metrics-reporter, you'll need to configure your topology as follows:

*  Specify `YOUR_GRAPHITE_SERVER` and `YOUR_GRAPHITE_PORT` values. 
```java
final Config config = new Config();
config.put(SimpleGraphiteStormMetricProcessor.GRAPHITE_HOST, YOUR_GRAPHITE_SERVER);
config.put(SimpleGraphiteStormMetricProcessor.GRAPHITE_PORT, YOUR_GRAPHITE_PORT);
```

Not let's configure the `MetricsConsumer` part:

*  Specify `MetricReporter` as the metric consumer.
*  Specify `YOUR_METRICS_REGEXP_STRING`, i.e. the metrics you want to report by providing an appropriate regular expression, (e.g., `(.*execute.*|.*latency.*|.*capacity.*)` to report metrics with the words "execute", "latency" or "capacity" in their name).
*  Specify your `StormMetricProcessor` implementation, in the example we're using the provided `SimpleGraphiteStormMetricProcessor` class.

```java
config.registerMetricsConsumer(MetricReporter.class,
                               new MetricReporterConfig(YOUR_METRICS_REGEXP_STRING,
                                                        SimpleGraphiteStormMetricProcessor.class.getCanonicalName()),
                               1);
```

The configuration block would look like so:
```java
final Config config = new Config();
config.put(SimpleGraphiteStormMetricProcessor.GRAPHITE_HOST, YOUR_GRAPHITE_SERVER);
config.put(SimpleGraphiteStormMetricProcessor.GRAPHITE_PORT, YOUR_GRAPHITE_PORT);
config.registerMetricsConsumer(MetricReporter.class,
                               new MetricReporterConfig(YOUR_METRICS_REGEXP_STRING,
                                                        SimpleGraphiteStormMetricProcessor.class.getCanonicalName()),
                               1);
... 
// submit your topology
```  

You can also set the Graphite reporting interval, if you don't, a default value of `30` seconds will be used.
```java
config.put(SimpleGraphiteStormMetricProcessor.REPORT_PERIOD_IN_SEC, YOUR_REPORTING_INTERVAL);
```

Some non-artistic screenshots:

![Graphite metric hierarchy](https://raw.githubusercontent.com/staslev/storm-metrics-reporter/master/screenshots/graphite-metrics-hierarchy.png "Graphite metric hierarchy")

![Execute Latency Metrics](https://raw.githubusercontent.com/staslev/storm-metrics-reporter/master/screenshots/graphite-capacity-metrics.png "Execute latency metrics (not provided by Storm directly)")