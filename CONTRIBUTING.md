# Contributing

Thanks for wanting to improve APIWings. Here is where each kind of change belongs.

| You want to... | Go to |
|---|---|
| Fix or improve an SDK, the CLI or the MCP package | Open an issue or a pull request in that repository |
| Report a problem with the hosted API (a post that failed, a wrong error, an outage) | [support@apiwings.com](mailto:support@apiwings.com) with the `request_id` |
| Ask for a new network, endpoint or feature | An issue in [apiwings-openapi](https://github.com/apiwings/apiwings-openapi) |
| Report a security issue | Privately, see [SECURITY.md](SECURITY.md) |

The APIWings API itself is closed source, so there is no repository to send an API patch to.

## How changes reach these repositories

The code here is published from our main repository, where it is built and tested together with the API. When you open a pull request, we review it here, apply it on our side with you as co-author, and it comes back in the next release, which closes your pull request. Your contribution keeps your name.

Some files are generated from the OpenAPI spec (for example `src/schema.ts` in the Node SDK). Do not edit them by hand: open an issue and we will fix the spec or the generator.

By contributing you agree that your contribution is licensed under the repository's license (MIT).

## Pull requests

- Keep them small and focused, with a test when you change behavior.
- Run the repository's tests before you push (see its README).
- Describe what changes for users.
