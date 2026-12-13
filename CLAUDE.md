# colab-editor-rs

Collaborative rich-text editor: Rust/WASM client (Yew) synced through a Cloudflare Worker
relay (Durable Object) using Automerge CRDT. See [README.md](README.md) for architecture
and [worker/README.md](worker/README.md) for the relay/protocol details.

## Rust changes

After any change to Rust code, always run, from the `client/` directory:

```bash
cargo fmt
cargo clippy --target wasm32-unknown-unknown -- -D warnings
```

Fix any warnings clippy raises rather than silencing them, unless there's a specific reason
to allow one (and if so, scope the `#[allow(...)]` as narrowly as possible with a comment
explaining why).

## Changelog
Date-based (`## YYYY-MM-DD`), one line per user-visible or architectural change (features, dependency swaps, removals). Skip formatting and typo fixes.
