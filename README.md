# Student Records - CSC418 Assignment 3 (Application repo)

Muhammad Ahmad (FA23-BDS-048)

A small Flask web app that saves student records (name, roll no, course) in a MySQL database.

* `app/app.py` - Flask web server (add, list and delete students, `/health` endpoint)
* `Dockerfile` - image for the web server
* `docker-compose.yml` - web server + MySQL (with a volume), both `restart: unless-stopped`
* `Jenkinsfile` - CI/CD pipeline: on every push it deploys the app and runs the Selenium tests
  from https://github.com/ahmad120-com/devops-assignment3-tests in a Docker container
  (headless Chrome). Test results are emailed to the author of the pushed commit
  (taken from `git log`, not hard-coded).

Live app: http://3.24.81.226

Pipeline test push.
