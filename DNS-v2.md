## Extending pktvisor DNS handler metrics

The objective of the DNSv2 effort is to provide a number of significant enhancements to the DNS metrics currently provided by the pktvisor DNS handler, *without* the constraint of requiring reverse compatibility. That said, the changes should be made to be compatible as much as possible but important or significant enhancements should not be precluded because of this.

The following enhancements should be considered candidates for DNSv2:
- Normalize *units of measure* across similar metrics (packets versus queries versus responses versus transactions)
- Consistency of interpretation of metrics when filters are applied
- Provide explicit inbound versus outbound DNS query metrics
- Extend support of DNS transaction metrics when filters are applied (such as RCODEs)
- Support for new filters, such as
  - ANSWER payload content of responses 
- Support for Prometheus/OpenMetrics style [histograms](https://github.com/OpenObservability/OpenMetrics/blob/main/specification/OpenMetrics.md#histogram)

## Metrics Structure

- All metrics should be based on transactions

Transaction data that needs to be cached from the query:
- QNAME
- ECS
- UDP/TCP
- Source IPv4/v6
- Destination IPv4/v6

Metric naming structure:
- dns
  - in
    - total
    - filtered
    - dnssec-signed
    - rcodes: noerror, nxdomain, refused, srvfail, nodata
    - cardinality
      - qname
    - rate (qps) [quantile or histogram?]
    - top
      - qnames for each rcode: noerror, nxdomain, refused, srvfail, nodata
      - asn/geo
      - qname2/3
      - qtype
      - slow
    - IPv4/v6
    - UDP/TCP
    - xact_time [histogram or quantile or both?]
    - timed_out
      - total
      - top
        - qname
        - asn/geo
        - source IPv4/v6
        - destination IPv4/v6
      - UDP/TCP
      - IPv4/v6
  - out
    - ...
  - unknown
    - ...