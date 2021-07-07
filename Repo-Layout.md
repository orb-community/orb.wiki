```
├── RFCs: Request for Comments (Architectural Proposals)
├── agent: orb ngent business logic
│   └── backend: abstraction layer for different orb sensors
│       └── pktvisor: pktvisor orb sensor
├── build: build time assets (created by make)
├── cmd: main entry points to services and agent
│   ├── agent: orb agent entry point (EDGE)
│   ├── fleet: fleet manager microservice (CORE)
│   ├── policies: policy manager microservice (CORE)
│   ├── prom-sink: prometheus sink microservice (CORE)
│   └── sinks: sink manager microservice (CORE)
├── docker
│   ├── configs
│   ├── nats
│   ├── nginx
│   │   └── snippets
│   ├── ssl
│   │   └── certs
│   └── templates
├── docs
│   └── images
├── fleet
│   ├── api
│   ├── postgres
│   └── redis
│       ├── consumer
│       └── producer
├── internal
│   └── httputil
├── localconfig
├── pkg
│   ├── config
│   ├── db
│   ├── errors
│   ├── mainflux
│   │   └── transformers
│   │       └── passthrough
│   └── types
├── policies
│   ├── api
│   │   ├── grpc
│   │   └── http
│   ├── backend
│   │   ├── orb
│   │   └── pktvisor
│   ├── pb
│   ├── postgres
│   └── redis
│       └── producer
├── promremotewrite
├── sinks
│   ├── api
│   ├── postgres
│   ├── redis
│   │   ├── consumer
│   │   └── producer
│   └── writer
│       ├── consumer
│       └── prom
└── ui
```