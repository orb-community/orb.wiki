These are the instructions for creating an account on https://beta.orb.live including auto provisioning an orb-agent.

1. If not registered, register a new account with email address and password at https://beta.orb.live/auth/register
1. Create a session token with the EMAILADDRESS and PASSWORD from registration: 
```bash
curl --location --request POST 'https://beta.orb.live/api/v1/tokens' \
--header 'Content-Type: application/json' \
--data-raw '{
"email": "EMAILADDRESS",
"password": "PASSWORD"
}'
```
1. Create a permanent agent provisioning token with the SESSIONTOKEN from above:
```bash

```


NOTE: Currently this token allows access to all API functionality, not just provisioning!
