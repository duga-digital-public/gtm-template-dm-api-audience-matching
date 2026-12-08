# Data Manager API - Audience Matching

A server-side Google Tag Manager tag from Duga Digital that adds users to, or removes them from, Google Ads Customer Match lists through Google's [Data Manager API](https://developers.google.com/data-manager/api).

## Before you start

- The tag runs in a **server** container.
- It authenticates with the service account your tagging server runs as. Enable the Data Manager API in that Google Cloud project and give the service account access to every destination account. Google's guide: [Set up API access](https://developers.google.com/data-manager/api/get-started/set-up-access).

## How it works

- **Audience action**: ingest (add) or remove.
- **Destinations**: one row per Customer Match list, with account ID, optional login account ID and list ID.
- **User data**: email, phone and address. By default they come from the event's `user_data`; the tag fields override them. Plain-text values are normalised and hashed with SHA-256; values that are already hashed are sent as they are. An address is only sent when first name, last name, country and postal code all have a value.
- **Multiple users**: instead of a single user, you can pass a pre-built array of up to 10,000 audience members.
- **Validate only**: the API checks the request without changing the list. Use it for testing.

## Licence

Apache 2.0. See [LICENSE](LICENSE).
