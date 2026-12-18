## What and why

<!-- What changes, and what problem it solves. Link the issue: "Closes #123". -->

## Checks

- [ ] `cargo fmt --all --check` and `cargo fmt --manifest-path crates/app/Cargo.toml --all --check`
- [ ] `cargo clippy --all-targets -- -D warnings` and `cargo app-clippy -- -D warnings`
- [ ] `cargo test` and `cargo app-test`
- [ ] I added or changed a test for this
- [ ] The command line and the app match, or the README says why not
- [ ] New app text is in every language in `crates/app/locales/app.yml`
- [ ] I added a line to `CHANGELOG.md` under `## Unreleased`
- [ ] I did not test on my real Claude setup, and nothing personal is in the code, tests or logs
- [ ] Nothing reads inside a sign-in (see CONTRIBUTING.md)
- [ ] I understand that my change may also be offered under MIT upstream (see *Licence* in CONTRIBUTING.md), or I say here that it should not be

## AI assistance

<!-- If an AI agent helped, name the model, the harness (for example Claude Code), or both. Commits
made with an agent must end with a `Co-Authored-By:` trailer naming each model that did the work in
that commit, the orchestrating model first if there are several. See CONTRIBUTING.md. -->

- [ ] No AI agent was used, **or** every commit it touched carries `Co-Authored-By:` trailers

## Tried on

<!-- Windows / macOS / Linux, and what you actually ran. Say what you could not try. -->
