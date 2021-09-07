These are the instructions for creating an account on https://beta.orb.live including auto provisioning an orb-agent.

1. If not registered, register a new account with email address and password at https://beta.orb.live/auth/register
1. Create a session `token` with the `EMAIL_ADDRESS` and `PASSWORD` from registration: 
```bash
curl --location --request POST 'https://beta.orb.live/api/v1/tokens' \
--header 'Content-Type: application/json' \
--data-raw '{
"email": "EMAIL_ADDRESS",
"password": "PASSWORD"
}'
```
3. Create a permanent agent provisioning token with the JWT `SESSION_TOKEN` from above:
```bash
curl --location --request POST 'https://beta.orb.live/api/v1/keys' \
--header 'Authorization: SESSION_TOKEN' \
--header 'Content-Type: application/json' \
--data-raw '{
"type": 2
}'
```
4. The output looks like the follow. Please note the `id` and the `value`
```json
{
    "id": "710c6a92-b463-42ec-bf24-8ae24eb13081",
    "value": "PERMANENT_TOKEN",
    "issued_at": "2021-09-07T15:29:49.70146088Z"
}
```
5. ***Currently this token allows access to all API functionality, not just provisioning!*** You can revoke this permanent token at any time with the following call, using the `id` field above:
```bash
curl --location --request DELETE 'beta.orb.live:80/api/v1/keys/PERMANENT_KEY_ID' \
--header 'Authorization: SESSION_TOKEN'
```