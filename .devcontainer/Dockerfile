FROM ubuntu:24.04

RUN apt-get update -y && \
    apt-get install -y \
        apt-transport-https \
        ca-certificates \
        curl \
        git \
        gnupg \
        lsb-release \
        unzip

# Install Azure CLI
RUN curl -sL https://aka.ms/InstallAzureCLIDeb | bash

# Install python
RUN apt-get update -y && \
    apt-get install -y \
        python3 \
        python3-pip

# Install tfenv
RUN git clone https://github.com/tfutils/tfenv.git ~/.tfenv && \
    ln -s ~/.tfenv/bin/* /usr/local/bin

ENV PATH "$PATH:$HOME/.tfenv/bin"

# Install trivy
RUN curl -sfL https://raw.githubusercontent.com/aquasecurity/trivy/main/contrib/install.sh | sh -s -- -b /usr/local/bin

# Copy github credentials
COPY id_ed25519 /root/.ssh/id_ed25519
RUN chmod 0400 /root/.ssh/id_ed25519