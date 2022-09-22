# Overview

Add a new `orb-agent` backend for [Cloudprober](https://cloudprober.org/) to support (at least) ping functionality.

# Goals

* Add first non-pktvisor backend to Orb system
* Add first "active" probe backend to Orb system (as opposed to "passive" tapping into data streams)
* Use Orb OpenTelemetry pipeline to ingest and sink cloudprober metrics, collecting ping latency histograms from all agents, visualize in TSDB/Grafana
* First integration with NetBox as source of truth which can drive external monitoring/visibility


