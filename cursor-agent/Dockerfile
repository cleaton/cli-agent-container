FROM debian:bookworm-slim

ARG BUILD_REV=0

ENV LANG=C.UTF-8 \
    HOME=/home/dev \
    PATH=/home/dev/.local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin

RUN set -eux; \
    echo "BUILD_REV=$BUILD_REV"; \
    apt-get update; \
    apt-get install -y --no-install-recommends bash curl tar xz-utils ca-certificates libstdc++6 sudo; \
    update-ca-certificates; \
    # Configure passwordless sudo for members of 'sudo' group
    printf '%%sudo ALL=(ALL) NOPASSWD:ALL\n' > /etc/sudoers.d/010-nopasswd-sudo; \
    chmod 0440 /etc/sudoers.d/010-nopasswd-sudo; \
    # Ensure HOME exists and run the official installer (which installs to $HOME/.local)
    mkdir -p "$HOME"; \
    bash -lc 'curl https://cursor.com/install -fsS | bash'; \
    # Make workspace and ensure permissive perms for mapped user
    mkdir -p /home/dev/workspace; \
    chmod 0777 "$HOME" /home/dev/workspace; \
    # Clean apt caches
    apt-get purge -y --auto-remove curl xz-utils; \
    rm -rf /var/lib/apt/lists/*

WORKDIR /home/dev/workspace

# The installer places `cursor-agent` in $HOME/.local/bin, which is on PATH
ENTRYPOINT ["cursor-agent"]
CMD ["--help"]




