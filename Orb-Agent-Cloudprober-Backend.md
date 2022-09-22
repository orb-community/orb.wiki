# Overview

Create new functionality in Orb that can provide [smokeping](https://oss.oetiker.ch/smokeping/) like functionality across an Orb agent fleet.

Target a new `orb-agent` backend for [Cloudprober](https://cloudprober.org/) to support (at least) ping functionality.

# Goals

* Add first non-pktvisor backend to Orb system
* Add first "active" probe backend to Orb system (as opposed to "passive" tapping into data streams)
* Use Orb OpenTelemetry pipeline to ingest and sink cloudprober metrics, collecting ping latency histograms from all agents, visualize in TSDB/Grafana
* First integration with NetBox as source of truth which can drive external monitoring/visibility


<img width="556" alt="Screen Shot 2022-09-22 at 9 59 27 AM" src="https://user-images.githubusercontent.com/195691/191767645-ba110c1b-1177-4efe-a783-6d5b78a558c1.png">
