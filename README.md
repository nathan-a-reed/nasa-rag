# nasa-rag

Code review against NASA's published coding rules with Amazon Bedrock. The first version reviews C code against a curated set of public NASA documents and cites the rule behind each finding.

**Status:** planning. The proposed design is in [docs/design.md](docs/design.md), with decisions in [docs/adr/](docs/adr/). Application code is added in upcoming changes.

## Standards

Work in this repository follows [CONTRIBUTING.md](CONTRIBUTING.md) and the shared standards in [`docs/standards/`](docs/standards), synced from [engineering-standards](https://github.com/nathan-a-reed/engineering-standards). Shared AWS accounts, deployment roles, and DNS come from [aws-foundation](https://github.com/nathan-a-reed/aws-foundation).

## License

[MIT](LICENSE)
