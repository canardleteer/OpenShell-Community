# syntax=docker/dockerfile:1.4

# SPDX-FileCopyrightText: Copyright (c) 2026 canardleteer
# SPDX-License-Identifier: Apache-2.0

# Goose + Rust sandbox image for OpenShell
#
# Builds on the goose community sandbox and adds the Rust toolchain.
# Build:  docker build -t openshell-goose-rust --build-arg BASE_IMAGE=openshell-goose .
# Run:    openshell sandbox create --from goose-rust

ARG BASE_IMAGE=ghcr.io/nvidia/openshell-community/sandboxes/goose:latest
FROM ${BASE_IMAGE}

USER root

# Native build deps for common Rust crates (openssl-sys, etc.).
# build-essential is inherited from the base sandbox.
RUN apt-get update && apt-get install -y --no-install-recommends \
        libssl-dev \
        pkg-config \
    && rm -rf /var/lib/apt/lists/*

# Install Rust toolchain (pinned for reproducibility).
# Toolchain lives under /usr/local; sandbox users write registry caches to /sandbox/.cargo.
ENV RUSTUP_HOME=/usr/local/rustup \
    CARGO_HOME=/usr/local/cargo \
    PATH=/usr/local/cargo/bin:/sandbox/.venv/bin:/usr/local/bin:/usr/bin:/bin

RUN curl -fsSL https://sh.rustup.rs | sh -s -- -y --default-toolchain 1.96.0 --profile default \
    && rustup component add rustfmt clippy \
    && chmod -R a+rX /usr/local/rustup /usr/local/cargo

# Copy sandbox policy and append Rust-specific Goose hints (general hints from goose base).
COPY policy.yaml /etc/openshell/policy.yaml
COPY .goosehints /tmp/goosehints.rust

# Writable cargo home under /sandbox for registry caches and build artifacts
RUN mkdir -p /sandbox/.cargo/registry /sandbox/.cargo/git && \
    cat /tmp/goosehints.rust >> /sandbox/.config/goose/.goosehints && \
    rm /tmp/goosehints.rust && \
    chown -R sandbox:sandbox /sandbox/.cargo /sandbox/.config/goose && \
    printf 'export CARGO_HOME="/sandbox/.cargo"\nexport RUSTUP_HOME="/usr/local/rustup"\nexport PATH="/usr/local/cargo/bin:/sandbox/.venv/bin:/usr/local/bin:/usr/bin:/bin"\n' \
        >> /sandbox/.bashrc && \
    chown sandbox:sandbox /sandbox/.bashrc

ENV CARGO_HOME=/sandbox/.cargo

USER sandbox

ENTRYPOINT ["/bin/bash"]
