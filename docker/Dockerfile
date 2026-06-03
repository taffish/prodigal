ARG PRODIGAL_VERSION=2.6.3
ARG PRODIGAL_SOURCE_SHA256=89094ad4bff5a8a8732d899f31cec350f5a4c27bcbdd12663f87c9d1f0ec599f
ARG DEBIAN_MIRROR=http://deb.debian.org/debian
ARG DEBIAN_SECURITY_MIRROR=http://deb.debian.org/debian-security

FROM debian:12-slim AS builder

ARG PRODIGAL_VERSION
ARG PRODIGAL_SOURCE_SHA256
ARG DEBIAN_MIRROR
ARG DEBIAN_SECURITY_MIRROR

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    sed -i \
      -e "s|http://deb.debian.org/debian-security|${DEBIAN_SECURITY_MIRROR}|g" \
      -e "s|http://deb.debian.org/debian|${DEBIAN_MIRROR}|g" \
      /etc/apt/sources.list.d/debian.sources; \
    apt-get -o Acquire::Retries=5 update; \
    apt-get -o Acquire::Retries=5 install -y --no-install-recommends \
        ca-certificates \
        curl \
        gcc \
        libc6-dev \
        make \
        tar \
    ; \
    rm -rf /var/lib/apt/lists/*

WORKDIR /tmp/build/prodigal

RUN set -eux; \
    curl --retry 5 --retry-delay 2 --retry-all-errors -fsSL \
      "https://github.com/hyattpd/Prodigal/archive/refs/tags/v${PRODIGAL_VERSION}.tar.gz" \
      -o prodigal.tar.gz; \
    echo "${PRODIGAL_SOURCE_SHA256}  prodigal.tar.gz" | sha256sum -c -; \
    tar -xzf prodigal.tar.gz --strip-components=1; \
    make -j1 CFLAGS="-pedantic -Wall -O0"; \
    install -D -m 0755 prodigal /opt/prodigal/bin/prodigal; \
    mkdir -p /opt/prodigal/share/doc/prodigal; \
    cp -a README.md LICENSE /opt/prodigal/share/doc/prodigal/; \
    printf "%s\n" "${PRODIGAL_VERSION}" > /opt/prodigal/share/doc/prodigal/VERSION; \
    /opt/prodigal/bin/prodigal -v 2>&1 | grep -Fx "Prodigal V${PRODIGAL_VERSION}: February, 2016" >/dev/null; \
    /opt/prodigal/bin/prodigal -h 2>&1 | grep -F "Usage:  prodigal" >/dev/null; \
    ldd /opt/prodigal/bin/prodigal | grep -E "libm|libc" >/dev/null

RUN set -eux; \
    tmp=/tmp/taf-prodigal-build-check; \
    rm -rf "$tmp"; \
    mkdir -p "$tmp"; \
    set +x; \
    seq="ATG"; \
    i=0; \
    while [ "$i" -lt 300 ]; do \
      seq="${seq}GCT"; \
      i=$((i+1)); \
    done; \
    seq="${seq}TAA"; \
    printf ">contig1\n%s\n" "$seq" > "$tmp/tiny.fna"; \
    set -x; \
    /opt/prodigal/bin/prodigal -p meta -q -i "$tmp/tiny.fna" -o "$tmp/genes.gff" -f gff -a "$tmp/proteins.faa" -d "$tmp/genes.ffn"; \
    test -s "$tmp/genes.gff"; \
    test -s "$tmp/proteins.faa"; \
    test -s "$tmp/genes.ffn"; \
    grep -F "Prodigal_v${PRODIGAL_VERSION}" "$tmp/genes.gff" >/dev/null; \
    grep -F ">contig1_1" "$tmp/proteins.faa" >/dev/null; \
    grep -F ">contig1_1" "$tmp/genes.ffn" >/dev/null; \
    rm -rf "$tmp"

FROM debian:12-slim

COPY --from=builder /opt/prodigal /opt/prodigal

RUN set -eux; \
    ln -s /opt/prodigal/bin/prodigal /usr/local/bin/prodigal; \
    command -v bash >/dev/null; \
    command -v grep >/dev/null; \
    command -v sed >/dev/null; \
    prodigal -v 2>&1 | grep -Fx "Prodigal V2.6.3: February, 2016" >/dev/null; \
    prodigal -h 2>&1 | grep -F "Usage:  prodigal" >/dev/null; \
    prodigal -h 2>&1 | grep -F -- "-p:  Select procedure (single or meta)." >/dev/null; \
    ldd "$(command -v prodigal)" | grep -E "libm|libc" >/dev/null

RUN set -eux; \
    tmp=/tmp/taf-prodigal-runtime-check; \
    rm -rf "$tmp"; \
    mkdir -p "$tmp"; \
    set +x; \
    seq="ATG"; \
    i=0; \
    while [ "$i" -lt 300 ]; do \
      seq="${seq}GCT"; \
      i=$((i+1)); \
    done; \
    seq="${seq}TAA"; \
    printf ">contig1\n%s\n" "$seq" > "$tmp/tiny.fna"; \
    set -x; \
    prodigal -p meta -q -i "$tmp/tiny.fna" -o "$tmp/genes.gff" -f gff -a "$tmp/proteins.faa" -d "$tmp/genes.ffn"; \
    test -s "$tmp/genes.gff"; \
    test -s "$tmp/proteins.faa"; \
    test -s "$tmp/genes.ffn"; \
    grep -F "Prodigal_v2.6.3" "$tmp/genes.gff" >/dev/null; \
    grep -F ">contig1_1" "$tmp/proteins.faa" >/dev/null; \
    grep -F ">contig1_1" "$tmp/genes.ffn" >/dev/null; \
    rm -rf "$tmp"

ENV PATH=/opt/prodigal/bin:${PATH}
ENV PRODIGAL_HOME=/opt/prodigal

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=prodigal
