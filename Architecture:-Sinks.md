
A **Sink** is a database or cloud location made available to send Agent output to, such as a time series database like Influx or Prometheus, a document store database like Elasticsearch or Splunk, or cloud storage like S3 or Azure blob storage.

## Sink Service

This microservices responsible for:
* User facing CRUD management of Sink configurations

## Backend Sink Handler Services

These microservices are responsible for:
* Backend specific sink integration functionality: communicating with the specific backend
