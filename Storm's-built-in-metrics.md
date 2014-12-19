Reporting Storm's built-in metrics
----------------------------------
To report Storm's built-in metrics using the storm-metrics-reporter, you'll need to configure your topology as follows:

1.  Specify `MetricReporter` as the metric consumer.
2.  Specify `YOUR_GRAPHITE_SERVER` and `YOUR_GRAPHITE_PORT` values. 
3.  Specify the metrics you want to report by providing an appropriate regular expression, in the example below we're reporting any metric that has the words "execute", "latency" or "capacity".
4.  Specify your `StormMetricGauge` implementation, in the example we're using the provided `SimpleGraphiteStormMetricGauge` class.

```java
final Config config = new Config();
config.put(MetricReporter.METRICS_HOST, YOUR_GRAPHITE_SERVER);
config.put(MetricReporter.METRICS_PORT, YOUR_GRAPHITE_PORT);
config.registerMetricsConsumer(MetricReporter.class,
                               new MetricReporterConfig("(.*execute.*|.*latency.*|.*capacity.*)",
                                                        SimpleGraphiteStormMetricGauge.class.getCanonicalName()),
                               1);
```

Screenshots
-----------

![Graphite metric hierarchy](https://raw.githubusercontent.com/staslev/storm-metrics-reporter/master/screenshots/graphite-metrics-hierarchy.png "Graphite metric hierarchy")

![Execute Latency Metrics](https://raw.githubusercontent.com/staslev/storm-metrics-reporter/master/screenshots/graphite-capacity-metrics.png "Execute latency metrics (not provided by Storm directly)")