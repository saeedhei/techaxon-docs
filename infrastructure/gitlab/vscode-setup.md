git remote set-url gitlab https://gitlab.techaxon.de/techaxon/xxxxxx.git
git remote -v
git ls-remote gitlab

# remove github
git remote remove origin

git push --set-upstream gitlab main
