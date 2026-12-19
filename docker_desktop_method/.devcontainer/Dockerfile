ARG UV_VERSION=0.12.7
FROM ghcr.io/astral-sh/uv:${UV_VERSION} AS uv

# Node is required by pi (22.19+). Keep node:24.
FROM node:24-bookworm-slim

ARG TZ
ENV TZ="$TZ"

# Install basic development tools and iptables/ipset
RUN apt-get update && apt-get install -y --no-install-recommends \
  ca-certificates wget curl \
  less \
  git \
  procps \
  sudo \
  fzf \
  zsh \
  unzip \
  gnupg2 \
  gh \
  iptables \
  ipset \
  iproute2 \
  dnsutils \
  aggregate \
  jq \
  nano \
  && apt-get clean && rm -rf /var/lib/apt/lists/*

# Install uv system-wide at a fixed version.
COPY --from=uv /uv /uvx /usr/local/bin/
RUN uv --version && uvx --version

ARG USERNAME=node

# Persist shell history
RUN mkdir /commandhistory \
  && touch /commandhistory/.bash_history \
  && chown -R $USERNAME /commandhistory

ENV DEVCONTAINER=true

# Workspace and pi state directory (mount a volume at /home/node/.pi-state in devcontainer.json)
RUN mkdir -p /workspace /home/node/.pi-state/agent && \
  chown -R node:node /workspace /home/node/.pi-state

WORKDIR /workspace
USER node

RUN cat > /home/node/.zshrc <<'EOF'
# Prompt: user@host cwd (git branch) %
autoload -Uz vcs_info colors && colors
precmd() { vcs_info }
zstyle ':vcs_info:git:*' formats ' (%b)'
setopt PROMPT_SUBST
PROMPT='%F{green}%n%f@%F{blue}%m%f %F{yellow}%~%f%F{magenta}${vcs_info_msg_0_}%f %# '

# History persisted on the /commandhistory volume
HISTFILE=/commandhistory/.zsh_history
HISTSIZE=10000
SAVEHIST=10000
setopt SHARE_HISTORY HIST_IGNORE_DUPS

# fzf key bindings (Debian package location)
[ -f /usr/share/doc/fzf/examples/key-bindings.zsh ] && source /usr/share/doc/fzf/examples/key-bindings.zsh
[ -f /usr/share/doc/fzf/examples/completion.zsh ] && source /usr/share/doc/fzf/examples/completion.zsh
autoload -Uz compinit && compinit
EOF

# pi's managed install links into ~/.local/bin
ENV PATH=/home/node/.local/bin:$PATH
ENV SHELL=/bin/zsh
ENV EDITOR=nano
ENV VISUAL=nano

# Install pi as the non-root user (default location: ~/.pi/agent/install)
RUN curl -fsSL https://pi.dev/install.sh | sh \
  && pi --version

# Runtime config/sessions live on the mounted volume, not the install dir
ENV PI_CODING_AGENT_DIR=/home/node/.pi-state/agent

# Seed pi's model config and skills
COPY --chown=node:node models.json /home/node/.pi-state/agent/models.json
COPY --chown=node:node skills/caveman/SKILL.md /home/node/.pi-state/agent/skills/caveman/SKILL.md

# Copy and set up firewall script
COPY init-firewall.sh /usr/local/bin/
USER root
RUN chmod +x /usr/local/bin/init-firewall.sh && \
  echo "node ALL=(root) NOPASSWD: /usr/local/bin/init-firewall.sh" > /etc/sudoers.d/node-firewall && \
  chmod 0440 /etc/sudoers.d/node-firewall
USER node
