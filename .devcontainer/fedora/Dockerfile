FROM fedora:44

RUN dnf -y upgrade --refresh \
    && dnf -y install \
       git curl wget vim sudo shadow-utils \
       python3 python3-pip nodejs npm \
       gcc gcc-c++ make \
    && dnf clean all

RUN useradd -m -s /bin/bash vscode \
    && echo "vscode ALL=(ALL) NOPASSWD:ALL" > /etc/sudoers.d/vscode \
    && chmod 0440 /etc/sudoers.d/vscode

USER vscode
WORKDIR /workspaces
