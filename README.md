# trello-cli

[![CI](https://github.com/RKeelan/trello-cli/actions/workflows/ci.yml/badge.svg)](https://github.com/RKeelan/trello-cli/actions/workflows/ci.yml)
[![Crates.io](https://img.shields.io/crates/v/trello-cli)](https://crates.io/crates/trello-cli)

A Rust CLI for Trello, optimized for AI agents.

## Installation

```bash
cargo install trello-cli
```

This installs the `trello` binary.

## Usage

```bash
trello login [--api-key <KEY>] [--api-token <TOKEN>]
trello card create <LIST> <NAME> [-d <DESC>] [-p <POSITION>] [-b <BOARD>]
trello card update <CARD_ID> [-d <DESC>] [-l <LABEL>]... [--clear-label <LABEL>]... [-c <TEXT>] [-a] [-r]
trello card move <CARD_ID> <POSITION>
trello card delete <CARD_ID>
trello card find <PATTERN> [-b <BOARD>] [-l <LIST>] [--json]
trello card show <CARD_ID> [--json] [--comments]
trello board show <BOARD_ID> [--json]
trello list show <LIST_ID> [--json]
trello list move <LIST_ID> <POSITION>
```

Position values: `top`, `bottom`, or a numeric value.

## Configuration

Get an API key from https://trello.com/power-ups/admin and generate a token for it. `trello login` prompts for both and saves them to the config file. Alternatively, set `TRELLO_API_KEY` and `TRELLO_API_TOKEN`, which take precedence over the config file when both are set.

## Development

```bash
git clone https://github.com/RKeelan/trello-cli.git
cd trello-cli
cargo build
cargo test
cargo fmt --all && cargo clippy --fix --all-targets -- -D warnings
cargo run -- --help
cargo install --path .  # Install from source
```
