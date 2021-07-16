
A **Sink** is a database or cloud location made available to send Agent output to, such as a time series database like Influx or Prometheus, a document store database like Elasticsearch or Splunk, or cloud storage like S3 or Azure blob storage.

## Sink Service ([orb-sinks](https://github.com/ns1labs/orb/tree/develop/sinks))

This microservices responsible for:
* User facing CRUD management of Sink configurations, including validation of backend specific sink configuration
* User facing list of available sink backends
* Producing system events during sink CRUD operations for other microservices to consume

## Backend Sink Handler Services

These services represent the implementation of different sink types, able to integrate with their specific database or cloud service.

These microservices are responsible for:
* Backend specific sink integration functionality: communicating with the specific backend
* Consuming appropriate metric output from the agents and sending it to the configured backend
* Maintaining status of the connection to the backend, including indicating failure state such as unable to connect

Current supported sink backends include:
* Prometheus

### Prometheus Sink ([orb-prom-sink](https://github.com/ns1labs/orb/tree/develop/cmd/prom-sink))

This microservices handles integration to Prometheus time series databases
