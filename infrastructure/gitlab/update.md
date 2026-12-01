cd /opt/gitlab

echo "=== GitLab and Runner image declarations ==="
grep -n -E 'image:|logging:|max-size|max-file' docker-compose.yml

echo "=== Compose validation ==="
sudo docker compose config --quiet

echo "=== Current service status ==="
sudo docker compose ps

.........................................

cd /opt/gitlab

sudo docker manifest inspect gitlab/gitlab-runner:alpine-v19.2.6 >/dev/null \
  && echo "Runner 19.2.6 image available"

sudo docker compose stop gitlab-runner

sudo sed -i \
  's|gitlab/gitlab-ce:latest|gitlab/gitlab-ce:19.2.11-ce.0|' \
  docker-compose.yml

sudo sed -i \
  's|gitlab/gitlab-runner:alpine|gitlab/gitlab-runner:alpine-v19.2.6|' \
  docker-compose.yml

grep -n -E 'image:|max-size|max-file' docker-compose.yml
sudo docker compose config --quiet

# result
gitlab/gitlab-ce:19.2.11-ce.0
gitlab/gitlab-runner:alpine-v19.2.6


sudo docker compose pull gitlab-runner
sudo docker compose up -d gitlab-runner

# Version Verification and Runner Connection
sudo docker exec gitlab-runner gitlab-runner --version
sudo docker exec gitlab-runner gitlab-runner verify
sudo docker compose ps



