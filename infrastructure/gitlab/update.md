cd /opt/gitlab

sudo docker manifest inspect \
  gitlab/gitlab-ce:19.5.9-ce.0 >/dev/null \
  && echo "GitLab 19.5.9 image available"

sudo docker manifest inspect \
  gitlab/gitlab-runner:alpine-v19.5.3 >/dev/null \
  && echo "Runner 19.5.3 image available"
.........................................................................
cd /opt/gitlab
sudo docker compose stop gitlab-runner
.........................................................................
sudo sed -i \
  's|gitlab/gitlab-ce:19.2.11-ce.0|gitlab/gitlab-ce:19.5.9-ce.0|' \
  docker-compose.yml

sudo sed -i \
  's|gitlab/gitlab-runner:alpine-v19.2.6|gitlab/gitlab-runner:alpine-v19.5.3|' \
  docker-compose.yml
.........................................................................
grep -n -E 'image:|max-size|max-file' docker-compose.yml
sudo docker compose config --quiet
.........................................................................
# Result
gitlab/gitlab-ce:19.5.9-ce.0
gitlab/gitlab-runner:alpine-v19.5.3
.........................................................................
sudo docker compose pull gitlab-runner
sudo docker compose up -d gitlab-runner
.........................................................................
sudo docker exec gitlab-runner gitlab-runner --version
sudo docker exec gitlab-runner gitlab-runner verify
sudo docker compose ps
