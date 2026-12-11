FROM docker.io/library/debian:13

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        autoconf \
        automake \
        build-essential \
        ca-certificates \
        git \
        libedit-dev \
        libpam0g-dev \
        libssl-dev \
        pkg-config \
        procps \
        zlib1g-dev \
    && rm -rf /var/lib/apt/lists/*

RUN install -d -m 0755 /var/empty \
    && useradd --system --home-dir /var/empty --shell /usr/sbin/nologin sshd \
    && groupadd --gid 1000 developer \
    && useradd --uid 1000 --gid developer --create-home --shell /bin/bash developer

ENV HOME=/home/developer
WORKDIR /workspace
USER developer
CMD ["bash"]
