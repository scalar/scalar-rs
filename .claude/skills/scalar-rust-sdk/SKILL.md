---
name: scalar-rust-sdk
description: "Rust SDK for Scalar API. Use when writing Rust code that calls Scalar API with the scalar-rs package: installing it, constructing and authenticating the client, and calling API operations."
---

# Scalar Rust SDK

Generated Rust client for Scalar API, published as `scalar-rs`. Use the generated client instead of hand-writing HTTP requests.

## Install

Add this to your `Cargo.toml`:

```toml
[dependencies]
scalar-rs = "0.5.0" # x-release-please-version
tokio = { version = "1", features = ["rt-multi-thread", "macros"] }
```

Or install via cargo:

```sh
cargo add scalar-rs
cargo add tokio --features rt-multi-thread,macros
```

## Client setup and authentication

```rust
use scalar_rs::Scalar;

let client = Scalar::builder().bearer_auth("…").o_auth2("…").build()?;

// Or, reading credentials from the environment:
let client = Scalar::from_env()?;
```

Set each credential with the builder setter of the same name, or call `from_env()` to read it from its environment variable. A variable that is not set is skipped rather than reported:

- `bearer_auth` (env: `BEARER_AUTH`) — Sets the bearer token sent in the `Authorization` header.
- `o_auth2` (env: `SCALAR_OAUTH_TOKEN`) — Authorization code with PKCE (S256), for apps acting on behalf of a Scalar user. Each scope implies the weaker ones.

## Calling operations

```rust
use scalar_rs::*;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let client = Scalar::from_env()?;

    let response = client.registry().list_all_api_documents().send().await?;

    println!("{:?}", response);

    Ok(())
}
```

Method names, parameter shapes, and response types are generated from the API description — do not guess them. Look up the exact call signature in [api.md](../../../api.md) before writing a call.

## Error handling

Fallible operations return `Result<_, Error>`. `Error::Api` carries the response `status`, `headers`, `request_id` and decoded `body`, and `api.kind()` classifies the status as an `ApiErrorKind` (non-exhaustive, so a match needs a `_` arm). Every other variant is a transport or decoding failure:

```rust
use scalar_rs::{ApiErrorKind, Error};

fn report<T>(result: Result<T, Error>) {
    match result {
        Ok(value) => { /* … */ }
        Err(Error::Api(api)) => match api.kind() {
            ApiErrorKind::NotFound => eprintln!("not found"),
            ApiErrorKind::RateLimit => eprintln!("rate limited; retry later"),
            ApiErrorKind::InternalServer => eprintln!("server error {}", api.status),
            _ => eprintln!("status {}: {:?}", api.status, api.body),
        },
        Err(other) => eprintln!("request failed: {other}"),
    }
}
```

## Requirements

- Rust 1.85 or later.
- An async runtime: the client is asynchronous, and the examples run on tokio.

## Reference files

- [README.md](../../../README.md) — full feature tour: authentication, error handling, raw responses, bringing your own HTTP client, testing with MockTransport, tracing, Cargo features, minimum supported Rust version.
- [api.md](../../../api.md) — complete catalogue of every operation with request and response types.
