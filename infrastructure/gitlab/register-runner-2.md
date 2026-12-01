# Backup
sudo cp -a /opt/gitlab/runner-config/config.toml \
  "/opt/gitlab/runner-config/config.toml.bak.$(date +%Y%m%d_%H%M%S)"



# set
cd /opt/gitlab

read -rsp "GitLab IAM Runner Token: " GLRT_TOKEN
echo

sudo docker compose run --rm gitlab-runner register \
  --non-interactive \
  --url "https://gitlab.techaxon.de" \
  --token "$GLRT_TOKEN" \
  --executor "docker" \
  --description "iam-ci-docker" \
  --tag-list "iam-ci" \
  --docker-image "node:22-bookworm-slim" \
  --docker-privileged=false \
  --docker-volumes "/cache"

REGISTER_EXIT=$?
unset GLRT_TOKEN

echo "Runner registration exit code: $REGISTER_EXIT"
