FROM rust:1.100.1-slim-bookworm@sha256:47145dcd375f5f2a29b245a79009b5a341c6001cf42e9bff5f5e5ab9f4abf16a

RUN rustup component add rustfmt \
    && mkdir /work \
    && chown 10001:10001 /work

COPY --chmod=0555 run.sh /usr/local/bin/rust-lab-runner
ENV HOME=/tmp TMPDIR=/tmp CARGO_NET_OFFLINE=true
USER 10001:10001
WORKDIR /work

# This deadline survives a backend crash or a lost Docker client connection.
ENTRYPOINT ["timeout", "--signal=KILL", "30s", "/usr/local/bin/rust-lab-runner"]
