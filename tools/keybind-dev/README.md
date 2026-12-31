# keybind-dev

Dev-only Blood CLI for verifying the plugin checkout. It is not shipped in the
Noctalia plugin and has no runtime role in `keybind-cheatsheet/`.

It runs:

- `tests/parser_spec.luau` against the standalone checkout when present
- the plugin's own `tests/expected.json` self-test fixtures in a Luau host mock

## Requirements

Install the Luau CLI and make it available as `luau` on `PATH`, or point
`LUAU` at the binary. On NixOS:

```sh
nix shell nixpkgs#luau -c bash -c 'cd tools/keybind-dev && blood run -- verify'
```

## Usage

From `tools/keybind-dev`:

```sh
blood run -- verify
blood run -- spec
blood run -- selftest
blood run -- verify --plugin ../../some-worktree/keybind-cheatsheet
```

`verify` skips the standalone parser spec when the plugin path points at an
upstream worktree that does not contain `tests/parser_spec.luau`.

## Development

```sh
blood check
blood test
blood lint
```
