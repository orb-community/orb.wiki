

<img src="https://raw.githubusercontent.com/ns1labs/orb/develop/docs/images/OrbArchitecturePolicy.png" width="800">

## Policy Service ([orb-policies](https://github.com/ns1labs/orb/tree/develop/policies))

This microservice is responsible for:

* Agent Policy management
  * `/policies/agent` User facing CRUD management of Agent Policies
* Dataset management
  * `/policies/dataset` User facing CRUD management of Datasets

## Agent Policy Data Model
| DB Field | JSON Field | Public | ReadOnly | Description |
| :- | :- | :-: | :-: | :- |
| `id` | `id` | X | X | UUIDv4 (known as `mf_thing_id` in the internal models because it comes from the mainflux thing id) |
| `mf_owner_id` |  |  |  | UUIDv4 tenant owner ID |
| `name` | `name` | X |  | A [name label](https://github.com/ns1labs/orb/wiki/Architecture:-Common-Patterns#name-labels) field |

| `tags` | `orb_tags` | X |  | [Orb tags](https://github.com/ns1labs/orb/wiki/Architecture:-Common-Patterns#orb-tags) field: defined through the API or UI |
| `ts_created` | `ts_created` | X | X | A timestamp of creation |



## Dataset Data Model
| DB Field | JSON Field | Public | ReadOnly | Description |
| :- | :- | :-: | :-: | :- |
| `id` | `id` | X | X | UUIDv4 |
| `mf_owner_id` |  |  |  | UUIDv4 tenant owner ID |
| `name` | `name` | X |  | A [name label](https://github.com/ns1labs/orb/wiki/Architecture:-Common-Patterns#name-labels) field |
| `description` | `description` | X |  | Description |
| `tags` | `tags` | X |  | [Orb tags](https://github.com/ns1labs/orb/wiki/Architecture:-Common-Patterns#orb-tags) field: defined through the API or UI |
| `ts_created` | `ts_created` | X | X | A timestamp of creation |
