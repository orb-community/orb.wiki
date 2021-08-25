

<img src="https://raw.githubusercontent.com/ns1labs/orb/develop/docs/images/OrbArchitecturePolicy.png" width="800">

## Policy Service ([orb-policies](https://github.com/ns1labs/orb/tree/develop/policies))

This microservice is responsible for:

* [Agent Policy](https://github.com/ns1labs/pktvisor/blob/develop/RFCs/2021-04-16-76-collection-policies.md) management
  * `/policies/agent` User facing CRUD management of Agent Policies
  * `/features/policies` User facing list of agent backends (e.g. pktvisor) and available modules and configuration options
  * produce system events during policy CRUD actions for consumption by other microservices, esp Fleet which communicates with the agents on policy events
    * Create: no agent comms action since policy is not in a dataset yet
    * Update: if policy is used in any datasets, send policy update RPC over group channel ID for each dataset
    * Delete: if policy is used in any datasets, set Dataset to Invalid and send dataset revoke over group channel ID for each dataset
  * expose [gRPC API](https://github.com/ns1labs/orb/blob/develop/policies/pb/policies.proto) for policy retrieval by other services
  * responsible for understanding the available agent backend (e.g. pktvisor) input modules, handler modules, and their configuration options (so that they can be exposed to the UI and verified during CRU operations. See related [pktvisor RFC](https://github.com/ns1labs/pktvisor/blob/develop/RFCs/2021-04-16-77-module-reflection.md)
* [Dataset](https://github.com/ns1labs/orb/blob/develop/RFCs/2021-04-16-5-orb-data-model.md#orb-datasets) management
  * `/policies/dataset` User facing CRUD management of Datasets
  * produce system events during dataset CRUD actions for consumption by other microservices, esp Fleet which communicates with the agents on dataset events
    * Create: validate. send Dataset RPC to agent group channel ID
    * Update: only tags and sinks can change so no agent comms
    * Delete: send dataset revoke over group channel ID
  * consult Sink service via gRPC to verify Sink ID
  * consult Fleet service via gRPC to verify Agent Group ID
  * verify agent policy ID
  * expose [gRPC API](https://github.com/ns1labs/orb/blob/develop/policies/pb/policies.proto) for dataset ID to sink ID mapping for sink services. This is so that sink consumers (like Prometheus) know which in configuration to use for which dataset


## Agent Policy Data Model
| DB Field | JSON Field | Public | ReadOnly | Description |
| :- | :- | :-: | :-: | :- |
| `id` | `id` | X | X | UUIDv4 |
| `mf_owner_id` |  |  |  | UUIDv4 tenant owner ID |
| `name` | `name` | X |  | A [name label](https://github.com/ns1labs/orb/wiki/Architecture:-Common-Patterns#name-labels) field |
| `description` | `description` | X |  | Description |
| `backend` | `backend` | X | | Agent backend this policy is for (e.g. `pktvisor`). Cannot change after creation. |
| `version` | `version` | X | X | A monotonically increasing counter starting at 0 on creation and increasing with each policy update |
| `policy` | `policy` | X |  | JSON: Agent backend specific policy data |
| `tags` | `tags` | X |  | [Orb tags](https://github.com/ns1labs/orb/wiki/Architecture:-Common-Patterns#orb-tags) field: defined through the API or UI |
| `ts_created` | `ts_created` | X | X | A timestamp of creation |


## Dataset Data Model
| DB Field | JSON Field | Public | ReadOnly | Description |
| :- | :- | :-: | :-: | :- |
| `id` | `id` | X | X | UUIDv4 |
| `mf_owner_id` |  |  |  | UUIDv4 tenant owner ID |
| `name` | `name` | X |  | A [name label](https://github.com/ns1labs/orb/wiki/Architecture:-Common-Patterns#name-labels) field |
| `agent_group_id` | `agent_group_id` | X |  | UUIDv4 agent group ID. cannot be updated once created. |
| `agent_policy_id` | `agent_policy_id` | X |  | UUIDv4 agent policy ID. cannot be updated once created. |
| `sink_id` | `sink_id` | X |  | array of UUIDv4 sink ID |
| `valid` | `valid` | X | X | Boolean field indicating whether the dataset is valid (based on the validity of its components) |
| `tags` | `tags` | X |  | [Orb tags](https://github.com/ns1labs/orb/wiki/Architecture:-Common-Patterns#orb-tags) field: defined through the API or UI |
| `ts_created` | `ts_created` | X | X | A timestamp of creation |

## Policy Feature Data Model
* `backend` String field of the name of the backend. Used when creating new agent policies in the `backend` field
* `description` Text field of the description of the agent backend
* `config` A JSON object of a description the backend configuration key/values that the UI should collect.

```
[
{
 "title": "Remote Host,
 "type": "string",
 "name": "remote_host"
},
...
]
```
