sudo python3 - <<'PY'
from pathlib import Path

path = Path("/opt/gitlab/runner-config/config.toml")
content = path.read_text()

parts = content.split("[[runners]]")
assert len(parts) == 3, "Expected exactly two runner entries."

iam = parts[2]

assert 'name = "iam-ci-docker"' in iam, "IAM runner not found."
assert "limit =" not in iam, "A runner limit already exists."
assert 'image = "node:22-bookworm-slim"' in iam, "Unexpected IAM Docker image."
assert "memory =" not in iam and "cpus =" not in iam, "Resource limits already exist."

iam = iam.replace(
    '  executor = "docker"\n',
    '  executor = "docker"\n  limit = 1\n',
    1
)

iam = iam.replace(
    '    image = "node:22-bookworm-slim"\n',
    '    image = "node:22-bookworm-slim"\n'
    '    memory = "1536m"\n'
    '    cpus = "2"\n',
    1
)

path.write_text("[[runners]]".join([parts[0], parts[1], iam]))

print("IAM Runner resource limits updated.")
PY
