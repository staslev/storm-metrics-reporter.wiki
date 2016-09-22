# SimpleJMXStormMetricProcessor

A simple way to export the builtin and custom metrics out of Storm is over JMX. This is done by the SimpleJMXStormMetricProcessor.

# Installation

The JMX Metric processor is already included, so you just need to add a proper version of `storm-metrics-reporter` to your `pom.xml`

# Configuration

You have two options to configure it: `storm.yaml` or in your topology.

## `storm.yaml`

Important note: When you use `storm.yaml`, you can't have any `conf.registerMetricsConsumer()` calls in your topology, the ones defined in the topology replace the ones from the file and they won't have any effect.

    topology.metrics.consumer.register:
      - class: "com.github.staslev.storm.metrics.MetricReporter"
        parallelism.hint: 1
        argument:
            - ".*"
            - "com.github.staslev.storm.metrics.yammer.SimpleJMXStormMetricProcessor"

## Topology

    conf.registerMetricsConsumer(MetricReporter.class,
                new MetricReporterConfig(".*", SimpleJMXStormMetricProcessor.class.getCanonicalName()),
                1);

# JMX Export

One way of using the metrics is through [Prometheus](https://prometheus.io/). As it's based on a pull principle, we have to provide the metrics to it. Luckily they provide a library for this: [jmx_exporter](https://github.com/prometheus/jmx_exporter)

## `jmx_exporter` configuration

Drop the `jmx_exporter-$version.jar` somewhere in your filesystem where Storm is allowed to read it. It might work too, if you add it to your topology as well, but we haven't tested if it's possible that way.

Add a `config.yaml` like they've [documented](https://github.com/prometheus/jmx_exporter/blob/master/README.md#configuration) it. A good place is right next to the jar file.

`hostPort` and `jmxUrl` are not required and might have no effect at all.

You can now load it by adding it to the `$task.childopts` in `storm.yaml`

All builtin and custom topology metrics are provided by `worker.childopts`. However the other daemons still provide some insights, especially all the internal JMX metrics of the JVM. Just take care to not cause port collisions.

    nimbus.childopts: "-Xmx1024m -Djava.net.preferIPv4Stack=true -javaagent:/opt/jmx_exporter/jmx_prometheus_javaagent-0.7-28afd9a5-wywy-20160922.115117-1.jar=1235:/opt/jmx_exporter/config.yaml"

The `=1235` specifies the port on which the metrics server is listening.

You can now see your metrics on `http://$ip:1234/metrics`

## Add it to Prometheus

Example config for Prometheus

    - job_name: my-topology
      scrape_interval: "30s"
      scrape_timeout: "30s"
      static_configs:
        - targets:
            - "supervisor-1:1234"
            - "supervisor-2:1234"
            - "nimbus:1235"
        - labels:
            alias: "My Super Aweseome Topology"

From there you can stick with Prometheus or add for example Grafana in front of it and enjoy the nice graphs.