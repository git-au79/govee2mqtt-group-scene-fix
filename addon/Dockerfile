ARG BUILD_FROM
FROM docker.io/library/rust@sha256:86234e857a413004348b471d11a4ebe1aa92d2eae2b6b143cac68fd1ac3c48be AS build
WORKDIR /src
RUN apt-get update -qq \
    && apt-get install -y --no-install-recommends ca-certificates curl cmake libssl-dev pkg-config \
    && rm -rf /var/lib/apt/lists/*
RUN curl -fLsS https://codeload.github.com/git-au79/govee2mqtt-group-scene-fix/tar.gz/84be3d6e4012e83dd2e3df6b6b16375c2d17c0a5 -o /tmp/source.tar.gz \
    && echo '9e18a634c33e3b1182e7e7b9d24d7484635894acb60bb3f0e6d06ea79951fe4a  /tmp/source.tar.gz' | sha256sum -c - \
    && tar -xzf /tmp/source.tar.gz --strip-components=1
ENV OPENSSL_NO_VENDOR=1 GOVEE_CI_TAG=2026.12.13-84be3d6
RUN cargo build --release --locked --bin govee

FROM ${BUILD_FROM}
RUN apt-get update -qq \
    && apt-get install -y --no-install-recommends libssl3 \
    && rm -rf /var/lib/apt/lists/*
COPY --chmod=0755 run.sh /run.sh
COPY --from=build /src/target/release/govee /app/govee
COPY --from=build /src/assets /app/assets/
COPY --from=build /src/AmazonRootCA1.pem /app/
CMD ["/run.sh"]
