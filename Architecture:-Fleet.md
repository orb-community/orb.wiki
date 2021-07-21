

<img src="https://raw.githubusercontent.com/ns1labs/orb/develop/docs/images/OrbArchitectureFleet.png" width="800">

## Fleet Service ([orb-fleet](https://github.com/ns1labs/orb/tree/develop/fleet))

This microservice is responsible for:

* Agent communications ([RPC list here](https://github.com/ns1labs/orb/blob/develop/fleet/comms_rpc.go))
  * process client RPC requests (e.g. request for policies)
  * send control plane RPC requests (e.g. list of groups an agent belongs to)
  * process heartbeats and capabilities from agents, maintain information about their state
  * consume system events from policy service to send agents policy updates in real time according to their group membership
* Agent management
  * `/agents` User facing CRUD management of Agents
  * especially bootstrapping a new agent to receive connection information (id, channel, key)
  * interact with mainflux things service (1:1 between agent and thing, and between agent and channel), maintaining things, channels, and their connection
* Agent Group management
  * `/agent_groups` User facing CRUD management of Agents Groups
  * provide gRPC service that allows policy service to verify agent groups during policy creation
  * interact with mainflux things service (1:1 between agent group and channel), maintaining connections between group channel and agents in the group

Agent Data Model
* `id` UUIDv4 (read only) (known as `mf_thing_id` in the internal models because it comes from the mainflux thing id)
* `name` A [name label](https://github.com/ns1labs/orb/wiki/Architecture:-Common-Patterns#name-labels) field
* `description` Text field
* `orb_tags` [Orb tags](https://github.com/ns1labs/orb/wiki/Architecture:-Common-Patterns#orb-tags) field
* `config` An JSON object representing backend specific configuration information
* `ts_created` A timestamp of date creation


