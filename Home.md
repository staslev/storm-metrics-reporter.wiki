What is storm-metrics-reporter?
------------------------------
storm-metrics-reporter provides various functionalities facilitating metrics reporting from Storm.  

It provides the following core features:
* Sending built-in Storm metrics to Graphite (or whatever, basically)
* Bolt capacity metrics (not one of Storm's built-in metrics, and a bit of a pain to calculate using Graphite's mathematical functions)
* Yammer metrics semantics over Storms metric mechanism
  * Counter
  * Gauge
  * Timer
  * Histogram
  * Meter