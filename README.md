# second-brain

A second brain built with Claude Code and Obsidian, following the LLM Wiki pattern: you capture sources, Claude maintains a linked wiki, and session checkpoints let any project resume where it left off.

Each piece is its own repository, included here as a submodule:

- [`second-brain-vault-template/`](https://github.com/thiagofmiranda/second-brain-vault-template): the vault template (folders, note templates, skills, hooks, installer).
- [`second-brain-infra/`](https://github.com/thiagofmiranda/second-brain-infra): index, hybrid search (text + meaning), link graph and MCP tools over the vault.

Clone with `git clone --recurse-submodules`. To start your own vault, see the template's README.
