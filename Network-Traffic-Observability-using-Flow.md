## Small Data Approach to Flow
Rather than attempt to collect all the Flow data for future processing, we are aiming for a _small data_ Flow approach where flow data is broken down into interface level (i.e. metrics are from a specific interface's perspective).

### Discovery Metrics
Flow data can be overwhelming, so a "discovery" mechanism would be helpful to get a digest of the data (devices, interfaces) without needing to provide detailed metrics. This could be used to observe what devices and interfaces are being referenced in the flow datagrams being received. This information could then be used to craft policy/handler/filter configurations, whether manually or automatically.

**Required Discovery Metrics**
* Metrics should be aggregated by device:
  * `flow_records_total` - how much flow data is being received?
  * `flow_top_in_interfaces_bytes` - what are the most active interfaces for this device?
  * `flow_top_in_interfaces_packets`  
  * `flow_top_out_interfaces_bytes`  
  * `flow_top_out_interfaces_packets`  

Sample Policy:
```yaml
handlers:
  modules:
    flow_discovery:
      config:
        enrichment: false
        topn_count: 20
      type: flow
      metric_groups:
        enable:
          - interfaces
        disable:
          - all
```
