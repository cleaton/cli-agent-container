# cursor-agent

## Concept

- Place exactly one `<name>.cursor-agent` bash script in your project. It defines any one-time bootstrap steps (e.g., toolchains, libs) that run inside the container.
- On first run of the shell function, a persistent container named `<name>-cursor-agent` is created, your project is mounted at `/home/dev/workspace`, and the bootstrap runs once.
- Subsequent runs reuse the same container and just invoke `cursor-agent` inside it.
- To re-bootstrap from scratch, remove the container: `docker rm -f <name>-cursor-agent`.

### Build

```bash
# Normal build
docker build --rm --platform linux/amd64 -t cursor-cli:latest .

# Force refresh of installer step (cache-bust)
docker build --rm --platform linux/amd64 \
  --build-arg BUILD_REV=$(date +%s) \
  -t cursor-cli:latest .

# Alternative: full no-cache and always pull base
# docker build --no-cache --pull=always -t cursor-cli:latest .
```

### Bootstrap notes

- Requires exactly one `<name>.cursor-agent` file in the current folder; it runs once on first container creation.
- The persistent container is named `<name>-cursor-agent`. Remove it with `docker rm -f <name>-cursor-agent` to re-run bootstrap.

### Expose as cursor-agent
Add this to your shell config for a shorter command:

```bash
cursor-agent() {
  # Minimal persistent container; requires exactly one <name>.cursor-agent in this directory
  local agent_files=()
  mapfile -t agent_files < <(ls -1 *.cursor-agent 2>/dev/null || true)
  if [ ${#agent_files[@]} -ne 1 ]; then
    echo "Expected exactly one .cursor-agent file in this directory, found ${#agent_files[@]}: ${agent_files[*]}"
    echo "Create a single <name>.cursor-agent or remove extras."
    return 1
  fi

  local agent_file="${agent_files[0]}"
  local agent_name="${agent_file%.cursor-agent}"
  local container_name="${agent_name}-cursor-agent"
  local marker="/home/dev/.cursor-agent/${agent_name}.bootstrapped"
  local host_uid="$(id -u)"
  local host_gid="$(id -g)"

  if ! docker inspect "$container_name" >/dev/null 2>&1; then
    docker run -d \
      --name "$container_name" \
      --group-add sudo \
      -v "$PWD:/home/dev/workspace:z" \
      -v "$HOME/.config/cursor:/home/dev/.config/cursor:z" \
      -w /home/dev/workspace \
      --entrypoint sh \
      cursor-cli:latest -lc 'idle=0; while :; do busy=0; for d in /proc/[0-9]*; do pid=${d##*/}; [ "$pid" != 1 ] && { busy=1; break; }; done; [ $busy -eq 1 ] && idle=0 || idle=$((idle+10)); [ $idle -ge 60 ] && exit 0; sleep 10; done' >/dev/null

    # Prepare matching user inside the container once (passwd/group + sudo)
    docker exec -it "$container_name" bash -lc "set -e; \
      getent group ${host_gid} >/dev/null || groupadd -g ${host_gid} hostgroup; \
      getent passwd ${host_uid} >/dev/null || useradd -u ${host_uid} -g ${host_gid} -d /home/dev -s /bin/bash hostuser; \
      usermod -aG sudo hostuser || true; \
      chown -R ${host_uid}:${host_gid} /home/dev || true"

  # Run bootstrap once as calling user; use sudo within the script for apt, etc.
  docker exec -it \
    -u "${host_uid}:${host_gid}" \
    -e HOME=/home/dev \
    -e PATH=/home/dev/.local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin \
    -w /home/dev/workspace "$container_name" \
    bash -lc "mkdir -p /home/dev/.cursor-agent; if [ ! -f '$marker' ]; then bash './$agent_file'; touch '$marker'; fi"
  fi

  # Ensure container is running (handles cases where it exited)
  docker start "$container_name" >/dev/null 2>&1 || true

  docker exec -it \
    -u "${host_uid}:${host_gid}" \
    -w /home/dev/workspace \
    "$container_name" cursor-agent "$@"
}
```

### Example

- Create a project bootstrap file (runs once):

```bash
cat > deno.cursor-agent <<'EOF'
#!/usr/bin/env bash
set -euo pipefail

export DEBIAN_FRONTEND=noninteractive
sudo apt-get update
sudo apt-get install -y --no-install-recommends git ca-certificates curl

curl -fsSL https://mise.run | sh
mise use --global deno@latest
EOF
```

- Use cursor agent in this project directory:

```bash
cursor-agent --help
```

- Reset/re-bootstrap later:

```bash
docker rm -f deno-cursor-agent
```

<!-- Usage via the shell function above. -->

### Notes

- Runs the official installer; see: [`https://docs.cursor.com/en/cli/installation`](https://docs.cursor.com/en/cli/installation)
- glibc base for maximum compatibility; minimal deps only.
- `$HOME/.local/bin` is on PATH; `ENTRYPOINT` is `cursor-agent`.
- For arm64 builds: `--platform linux/arm64`.

### Troubleshooting

- Error: "container <id> is not running" when restarting the agent after moving the project folder.
  - Cause: the persistent container has bind mounts to the original path; after moving the folder, mounts no longer match.
  - Fix: remove and recreate the container from the new location.
    - docker rm -f <name>-cursor-agent
    - cursor-agent --help

### References

- Cursor CLI install docs: [`https://docs.cursor.com/en/cli/installation`](https://docs.cursor.com/en/cli/installation)




