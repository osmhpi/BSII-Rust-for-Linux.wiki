# `rust-analyzer`

To properly use `rust-analyzer`, a `rust-project.json` is needed, because no `Cargo.toml` is present.
To generate it:
```bash
make LLVM=1 rust-analyzer
```
