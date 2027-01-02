# Changelog

## 0.1.3 - 2027-01-02

### Fixes and other changes

- chore(deps): bump 3 dependencies to their latest releases (#6) (ccf7dee)

## 0.1.2 - 2027-01-02

### Fixes and other changes

- chore(deps): bump 2 dependencies to their latest releases (#3) (5194b3a)

## 0.1.1 - 2026-12-29

- Published to crates.io: Cargo.toml no longer says `publish = false` (left over
  from the dotfiles crate), which made 0.1.0's cargo publish fail.

## 0.1.0 - 2026-12-29

First version in its own repository: extracted from
[nixos-dotfiles](https://github.com/Industrial/nixos-dotfiles) `rust/tools/vgc`
with its history. The binary is still `vgc`.

Voltaic 3.1.0 (from 0.3.0). `src/*.vlt` is the Voltaic 3 surface, produced by
`voltaic lift` from the Rust that Voltaic 0.3.0 generated, gated on building
the same Rust: the program and its tests are unchanged. What lift could not
spell in Voltaic 3 it kept in `rust` blocks; rewriting those idiomatically is
follow-up work. nix-store-core comes from crates.io (id_vstore).
