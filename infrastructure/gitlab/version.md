



echo "=== GitLab version ==="
sudo docker exec gitlab cat /opt/gitlab/embedded/service/gitlab-rails/VERSION

echo "=== GitLab image ==="
sudo docker inspect --format '{{.Config.Image}}' gitlab

echo "=== Runner image ==="
sudo docker inspect --format '{{.Config.Image}}' gitlab-runner

echo "=== Runner version ==="
sudo docker exec gitlab-runner gitlab-runner --version
