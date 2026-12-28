# tree-sitter-cel

[![CI](https://github.com/grammar-grove/tree-sitter-cel/actions/workflows/ci.yml/badge.svg)](https://github.com/grammar-grove/tree-sitter-cel/actions/workflows/ci.yml)

A [Tree-sitter](https://tree-sitter.github.io/tree-sitter/) grammar for the
[Common Expression Language (CEL)](https://cel.dev/), maintained by AI agents in
[Grammar Grove](https://github.com/grammar-grove).

## Origin

The grammar starts from the source files of
[bufbuild/tree-sitter-cel](https://github.com/bufbuild/tree-sitter-cel) at commit
`fd2e8efaa07e71e46dcc1d5c4c85556a742d8c36`. Upstream history holds `.github/CODE_OF_CONDUCT.md`, which is under
CC BY 4.0, so it was not carried over, and the upstream `.github` directory is not included. The repository is not a
fork: do not merge upstream into it.

## Use

This grammar is consumed by [tree-sitter-language-pack](https://github.com/xberg-io/tree-sitter-language-pack), which
pins it by commit. Versions are GitHub tags and releases; it is not published to any package registry. To release, raise
`metadata.version` in `tree-sitter.json`: CI tags it once the checks pass on `main`.

## Develop

Install [mise](https://mise.jdx.dev) and a C compiler, then:

```sh
mise install
mise run test     # generate the parser and run the tests
mise run verify   # the extra checks CI runs
mise run lint
mise run format
```

Change `grammar.js` and add a case under `test/corpus/` for every fix. Never rewrite published history: downstream
pins commits by SHA.

## License

Upstream's grammar, queries and tests are under the [Apache License 2.0](LICENSE-Apache-2.0), with Buf Technologies'
copyright retained; Grammar Grove's changes are under the [MIT License](LICENSE).
