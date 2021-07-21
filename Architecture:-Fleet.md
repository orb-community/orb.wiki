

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
* `channel_id` Communication channel ID (UUIDv4), unique to this agent and created at agent creation (read only)
* `agent_tags` [Orb tags](https://github.com/ns1labs/orb/wiki/Architecture:-Common-Patterns#orb-tags) field: sent in by the agent when it connects (read only)
* `orb_tags` [Orb tags](https://github.com/ns1labs/orb/wiki/Architecture:-Common-Patterns#orb-tags) field: defined through the API or UI
* `agent_metadata` JSON object sent in by the agent representing its Capabilities (read only)
* `state` Current connection status of the agent, one of: 'new', 'online', 'offline', 'stale', 'removed' (read only)
* `ts_created` A timestamp of date creation (read only)
* `last_hb_data` JSON object sent in by the agent as its last heartbeat (read only)
* `ts_last_hb` A time stamp of the last heartbeat that was received (read only)

Agent Group Data Model

* `tags` 
* `ts_created` A timestamp of date creation (read only)

| DB Field | JSON Field | Public | ReadOnly | Description |
| :- | :- | :-: | :-: | :- |
| `id` | `id` | X | X | UUIDv4 |
| `name` | `name` | X |  | A [name label](https://github.com/ns1labs/orb/wiki/Architecture:-Common-Patterns#name-labels) field |
| `mf_channel_id` | `channel_id` |  | X | Communication channel ID (UUIDv4), unique to this group and created at a group creation |
| `tags` | `tags` | X |  | [Orb tags](https://github.com/ns1labs/orb/wiki/Architecture:-Common-Patterns#orb-tags) field: defined through the API or UI |
| `ts_created` | `ts_created` | X | X | A timestamp of creation |
