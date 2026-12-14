FROM rust:1.100.1-slim-bookworm@sha256:e7e97f5b70b6b2ddad4aa07a235d2cf56863618ea254483aebf9e93fbac6f3bc

RUN rustup component add rustfmt \
    && mkdir /work \
    && chown 10001:10001 /work

COPY --chmod=0555 run.sh /usr/local/bin/rust-lab-runner
ENV HOME=/tmp TMPDIR=/tmp CARGO_NET_OFFLINE=true
USER 10001:10001
WORKDIR /work

# This deadline survives a backend crash or a lost Docker client connection.
ENTRYPOINT ["timeout", "--signal=KILL", "30s", "/usr/local/bin/rust-lab-runner"]
