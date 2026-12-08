# POSTMAN_API

Postman collections and environments for the Teepee API.

## Contents

| File | Purpose |
| --- | --- |
| `collections/Teepee - Getting Started.postman_collection.json` | Starter requests: token, reading a form, reading a single record, reading with relations |
| `environments/Teepee.postman_environment.json` | Variables (base URL, routes, form name, start date). No secrets. |

## Import into Postman

1. Postman > **Import** > select both JSON files.
2. Select the **Teepee** environment in the top-right corner.
3. Replace the three `TO_COMPLETE_FROM_SWAGGER` values with the exact paths from the Teepee Swagger.
4. Enter `client_id` and `client_secret` (Teepee > API configuration) **in the "current value" column only**.
5. Run request 1, then request 2.

## Requests

1. **Get the token**: POST with the client ID and secret. The script saves the token in the environment (valid for 1 hour).
2. **Read a form since a date** (`object data`): GET with `lastDate`. Returns the data from that date up to now.
3. **Read a single record**: GET with an object ID.
4. **Read with relations** (`object data with relation`): a POST that creates nothing; the body describes the relations to return. The body provided is a template to replace with the Swagger example.

## Things to know about the Teepee API

- Any request that runs longer than **3 minutes** is stopped and returns nothing: always filter with `lastDate` or an object ID.
- `lastDate` has no end date: data is always returned up to now.
- Empty fields do not appear in responses.
- `object data` returns empty relations: use request 4.
- Form and relation names are their **technical names**, not the display names.

## Security

This repository is **public**. Never commit a client ID, secret or token:

- the secret variables in the exported environment are empty;
- before any export from Postman, check that these values are empty;
- `*.local.json` and `*.secret.json` files are ignored by Git.
