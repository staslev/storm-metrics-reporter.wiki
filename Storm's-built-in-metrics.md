To report Storm's built-in metrics using the storm-metrics-reporter, you'll need to configure your topology as follows:

1.  Specify `MetricReporter` as the metric consumer.
2.  Specify `YOUR_GRAPHITE_SERVER` and `YOUR_GRAPHITE_PORT` values. 
3.  Specify `YOUR_METRICS_REGEXP_STRING`, i.e. the metrics you want to report by providing an appropriate regular expression, (e.g., "(.*execute.*|.*latency.*|.*capacity.*)" to report metrics with the words "execute", "latency" or "capacity" in their name).
4.  Specify your `StormMetricGauge` implementation, in the example we're using the provided `SimpleGraphiteStormMetricGauge` class.

```java
final Config config = new Config();
config.put(MetricReporter.METRICS_HOST, YOUR_GRAPHITE_SERVER);
config.put(MetricReporter.METRICS_PORT, YOUR_GRAPHITE_PORT);
config.registerMetricsConsumer(MetricReporter.class,
                               new MetricReporterConfig(YOUR_METRICS_REGEXP_STRING,
                                                        SimpleGraphiteStormMetricGauge.class.getCanonicalName()),
                               1);
```

![Graphite metric hierarchy](https://raw.githubusercontent.com/staslev/storm-metrics-reporter/master/screenshots/graphite-metrics-hierarchy.png "Graphite metric hierarchy")

![Execute Latency Metrics](https://raw.githubusercontent.com/staslev/storm-metrics-reporter/master/screenshots/graphite-capacity-metrics.png "Execute latency metrics (not provided by Storm directly)")