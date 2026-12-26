# Contributing

## Sign your commits

Contributions are accepted under this repository's [license](LICENSE), MITNC-1.0, with the [Developer Certificate of Origin 1.1](https://developercertificate.org/). Sign every commit to confirm that you have the right to submit it:

```sh
git commit -s
```

MITNC-1.0 is a source-available license, not an open source license. Where the certificate says "the open source license indicated in the file", it means MITNC-1.0 for this repository.

Every commit in a pull request needs a `Signed-off-by` line before it can be merged.

## Work on one adapter at a time

- Keep a change inside one `adapters/<name>/` directory where possible. Put shared changes to `protocol/`, `sdk/` or `conformance/` in their own pull request.
- Record user-visible changes in that adapter's `CHANGELOG.md`.
- To propose a new adapter, open an issue first. Say where the agent runs and which official interface it offers.

## Rules for adapters

- Pass messages on as written. Do not summarize or rewrite them.
- A reply must come from the agent itself. Do not send canned replies on its behalf.
- Use only interfaces the agent's provider permits. Do not import cookies or browser sessions.
- Read credentials at run time. Keep them out of messages, URLs, logs and packages.

## Tests and data

Use mock services and made-up data. Never commit real tokens, account details, private addresses or private messages.

## Third-party code

List any code you did not write in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md): source URL, commit, source file, destination file, license, and what you changed. Keep its original license and notices. Code with an unclear source or license cannot be merged.
