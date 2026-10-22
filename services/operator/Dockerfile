# Build context is the repository root (Cargo workspace), e.g.:
#   docker build -f services/operator/Dockerfile .
FROM rust:1-bookworm AS builder
WORKDIR /src

# Compile the dependency tree in its own layer, using stub sources, so that
# source changes only rebuild the two workspace crates instead of every crate.
COPY Cargo.toml Cargo.lock ./
COPY lib/crds/Cargo.toml lib/crds/Cargo.toml
COPY services/operator/Cargo.toml services/operator/Cargo.toml
RUN --mount=type=cache,target=/usr/local/cargo/registry \
    mkdir -p lib/crds/src/main/rust services/operator/src \
    && echo 'fn main() {}' > lib/crds/src/main/rust/main.rs \
    && : > lib/crds/src/main/rust/lib.rs \
    && echo 'fn main() {}' > services/operator/src/main.rs \
    && cargo build --release --locked -p operator

COPY lib/crds/src/main/rust lib/crds/src/main/rust
COPY services/operator/src services/operator/src
# Docker preserves the sources' (older) mtimes, which would make Cargo treat the
# stub artifacts as fresh. Touch the sources so the workspace crates rebuild.
RUN --mount=type=cache,target=/usr/local/cargo/registry \
    find lib/crds/src/main/rust services/operator/src -type f -exec touch {} + \
    && cargo build --release --locked -p operator \
    && cp target/release/operator /operator

FROM gcr.io/distroless/cc-debian12:nonroot
COPY --from=builder /operator /usr/local/bin/operator
ENTRYPOINT ["/usr/local/bin/operator"]
