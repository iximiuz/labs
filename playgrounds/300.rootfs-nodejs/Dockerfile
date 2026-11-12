# syntax=docker/dockerfile:1
ARG ROOTFS_RELEASE
FROM ghcr.io/iximiuz/labs/rootfs:ubuntu-docker-${ROOTFS_RELEASE}

ARG LAB_USER
ARG NERDCTL_VERSION
ARG NERDCTL_CNI_VERSION
ARG NVM_VERSION

USER root
ENV HOME=/root

# Some Node.js versions require libatomic1 to be installed.
RUN apt-get update && apt-get install -y libatomic1

RUN --mount=type=bind,source=scripts,target=/tmp/scripts /tmp/scripts/get-nerdctl.sh


USER $LAB_USER
ENV HOME=/home/$LAB_USER

RUN <<EOR
#!/bin/bash
set -euo pipefail

curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v${NVM_VERSION}/install.sh | bash

export NVM_DIR="$([ -z "${XDG_CONFIG_HOME-}" ] && printf %s "${HOME}/.nvm" || printf %s "${XDG_CONFIG_HOME}/nvm")"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"

# The "node" alias would pick up pre-releases too (e.g., v27.0.0-alpha with npm 12).
nvm install --lts

# The first install sets the default alias to "lts/*". Every remote listing (nvm ls-remote,
# nvm version-remote) rewrites the lts/* aliases, so after the next LTS patch release the default
# would point at a version that isn't installed, and new shells would get no node/npm at all.
nvm alias default "$(nvm current)"

nvm cache clear
EOR

RUN <<EOF
set -eu

code-server --install-extension christian-kohler.npm-intellisense
code-server --install-extension dbaeumer.vscode-eslint
code-server --install-extension esbenp.prettier-vscode
EOF

COPY 300.rootfs-nodejs/welcome $HOME/.welcome