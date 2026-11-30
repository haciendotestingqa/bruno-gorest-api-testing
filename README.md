# Bruno · GoRest API testing

[![Bruno](https://img.shields.io/badge/Bruno-API%20collection-F4AA41)](https://www.usebruno.com/)
[![API](https://img.shields.io/badge/API-GoRest%20REST-0A7BBB)](https://gorest.co.in/)

[Bruno](https://www.usebruno.com/) collection that tests the public [GoRest](https://gorest.co.in/) users API: list, create, read and delete a user, with assertions on status codes and response data.

**Built by** [@haciendotestingqa](https://github.com/haciendotestingqa)

## What it covers

Requests run in this order (`seq`). The `Adding a user` request stores the new user id, which the next requests reuse.

| # | Request | Method | What it asserts |
|---|---------|--------|-----------------|
| 1 | Listing users | GET | Status `200` |
| 2 | Adding a user | POST | Status `201` and the returned `name` matches the one sent |
| 3 | Listing user by ID | GET | Status `200` for the id created in step 2 |
| 4 | Listing user by Id y Nombre | GET | Response is an array and every item has a numeric `id` and a string `name` |
| 5 | Delete user by Id | DELETE | Status `204` for the id created in step 2 |
| 6 | Listing users_1 | GET | Status `200` |
| 7 | Listing users 2 | GET | Status `200` |

## Quick start

1. Create a personal access token at [gorest.co.in/my-account/access-tokens](https://gorest.co.in/my-account/access-tokens).
2. Clone the repo and put the token in `collection.bru` (variable `token_GoRestAPI`, currently `YOUR_PERSONAL_TOKEN`).
3. Run the collection:
   - **Bruno app:** *Open Collection* → select this folder → *Run*.
   - **Bruno CLI:**

     ```bash
     git clone https://github.com/haciendotestingqa/bruno-gorest-api-testing.git
     cd bruno-gorest-api-testing
     npx @usebruno/cli run
     ```

> [!WARNING]
> Never commit your real token. Without a valid token every request returns `401 Invalid token` and the tests fail.
