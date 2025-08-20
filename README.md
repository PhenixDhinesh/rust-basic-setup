# spawn_window_poc_manual

This is a basic Rust project, serving as a proof-of-concept for window spawning. Currently, it prints "Hello, world!".

## Setup

This section guides you through setting up your development environment for this Rust project.

1. **Install Rust:** If you don't have Rust installed, you can do so using `rustup`, the official Rust toolchain installer. This command downloads and installs the Rust programming language, Cargo (Rust's package manager), and other common tools.
   ```bash
   curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
   ```

2. **Toolchain:** This project is configured to use the `stable` Rust toolchain. It also requires the `rustfmt` (for code formatting) and `clippy` (for linting) components. These should be installed automatically by `rustup` when you first set up Rust, or they can be added manually if missing:

   ```bash
   rustup component add rustfmt clippy
   ```

## Basic Commands

These are the fundamental commands for working with Rust projects using Cargo.

* **Run the project:**

  ```bash
  cargo run
  ```

  Compiles and executes the current package. This is useful for quickly testing your application.

* **Build the project:**

  ```bash
  cargo build
  ```

  Compiles the current package and its dependencies, creating an executable in the `target/debug/` directory. This command is used when you want to compile without running.

* **Format code:**

  ```bash
  cargo fmt --all
  ```

  Automatically formats your Rust code according to the project's `rustfmt.toml` configuration. This ensures consistent code style across the project.

* **Check for lints:**

  ```bash
  cargo clippy --all-targets --all-features -- -D warnings
  ```

  Runs Clippy, a Rust linter, to catch common mistakes and improve your code. The project is configured with specific lint levels in `Cargo.toml`.

* **Run tests:**

  ```bash
  cargo test --all --all-features
  ```

  Executes all unit and integration tests defined in your project. This is crucial for verifying the correctness of your code.

## Git Hooks (cargo-hook)

This project uses [`cargo-hook`](https://crates.io/crates/cargo-hook) to manage Git hooks, which automate tasks before commits and pushes to maintain code quality and consistency.

1. **Install cargo-hook (once per machine):**

   ```bash
   cargo install cargo-hook
   ```

2. **Configure hooks in `Cargo.toml`:**

   ```toml
   [package.metadata.hooks]
   pre-commit = "cargo fmt --all -- --check && cargo clippy --all-targets --all-features -- -D warnings"
   pre-push   = "cargo test --all --all-features"
   ```

3. **Install hooks into `.git/hooks/`:**

   ```bash
   cargo hook install
   ```

### Hook Behavior

* **Pre-commit Hook:**
  Runs `cargo fmt --all -- --check` (checks code formatting without modifying files) and
  `cargo clippy --all-targets --all-features -- -D warnings` (runs linter with warnings as errors) before each commit.
  This prevents unformatted or lint-violating code from being committed.

* **Pre-push Hook:**
  Runs `cargo test --all --all-features` before each push.
  This ensures all tests pass successfully before pushing, preventing broken code from reaching the main branch.

## Notes

* Lint levels are configured in `Cargo.toml [lints]`.
* Use `clippy.toml` only if you want to tweak numeric thresholds (e.g., `too-many-arguments-threshold`).
* The project enforces formatting and linting both locally (via hooks) and can be extended to CI workflows.