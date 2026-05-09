A (mildly) opinionated [`cargo-generate`](https://crates.io/crates/cargo-generate) template for Rust projects, from the author of [The Secrets of Rust: Tools](https://bitfieldconsulting.com/books/rust-tools) and [The Rust Spellbook](https://bitfieldconsulting.com/books/rust-spellbook).

It includes GitHub CI actions for:

* Security audit with `cargo-deny`
* `cargo fmt` and Clippy `pedantic` checks
* Test on `stable` for Linux, Windows, and macOS
* Test on `nightly`

It also preconfigures some restrictive, but (I think) important Clippy lints:

* `as_conversions` — Prefer `T::from()` or `T::try_from()`; `as` can truncate
* `arithmetic_side_effects` — the standard arithmetic operators silently wrap on overflow in the `release` profile, which is usually wrong. Prefer `checked_add`, etc.
* `unwrap_used` — instead, use `expect` to supply a reason for the crash (or, even better, don't crash at all)

The project's `README.md` file is automatically included in the crate documentation.
