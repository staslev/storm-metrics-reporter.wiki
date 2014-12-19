Custom metrics & Yammer metrics API
----------------------------------
You can also report custom metrics with storm-metrics-reporter, i.e., metrics that are not built into Storm, and are not emitted by default.

Storm 0.9 introduced a custom metric reporting API, which can be used just for that. storm-metrics-reporter leverages this feature to allow users to use the good old Yammer metrics API in a transparent manner. In other words, users report to Yammer metric API and these metrics are then transported by storm-metric-reporter using Storm's metric infrastructure.

To take utilize Yammer API, one will need to do the following in your bolt's `prepare` method:

```java
@Override
public void prepare(@SuppressWarnings("rawtypes") final Map stormConf,
                    final TopologyContext context,
                    final OutputCollector collector) {
  ...
  final StormYammerMetricsAdapter stormYammerMetricsAdapter = 
  StormYammerMetricsAdapter.configure(stormConf, context, new MetricsRegistry());
...
}
```

You can also store the `StormYammerMetricsAdapter` instance in a field, and use it later, outside of the `prepare` method.

Using a `StormYammerMetricsAdapter` instance you can create Yammer metrics and use them as you would outside of Storm, in a "regular" application:

```java
Counter counter = stormYammerMetricsAdapter.createCounter(component, methodName);
counter.inc();
```

Metrics reported using `StormYammerMetricsAdapter` will make their way to the metric consumer bolt just as the built-in metrics. Using this feature along a Graphite metric sender (see [Storm's-built-in-metrics](https://github.com/staslev/storm-metrics-reporter/wiki/Storm's-built-in-metrics)), you can have an end to end metrics flow from Strom to Graphite, with Yammer API metrics.