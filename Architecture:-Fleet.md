

<img src="https://raw.githubusercontent.com/ns1labs/orb/develop/docs/images/OrbArchitectureFleet.png" width="800">

## Fleet Service ([orb-fleet](https://github.com/ns1labs/orb/tree/develop/fleet))

This microservice is responsible for:
* `/agents` User facing CRUD management of Agents
* `/agent_groups` User facing CRUD management of Agents Groups
* 



Agent Data Model
* `id` UUIDv4 (read only)
* `name` A [name label](https://github.com/ns1labs/orb/wiki/Architecture:-Common-Patterns#name-labels) field
* `description` Text field
* `orb_tags` [Orb tags](https://github.com/ns1labs/orb/wiki/Architecture:-Common-Patterns#orb-tags) field
* `config` An JSON object representing backend specific configuration information
* `ts_created` A timestamp of date creation


