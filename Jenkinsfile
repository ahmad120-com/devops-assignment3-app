// CSC418 Assignment 3 - Jenkins pipeline (Muhammad Ahmad, FA23-BDS-048)
// Trigger : GitHub webhook on push to the APPLICATION repo
// Stages  : fetch app -> build & deploy (Docker Compose) -> wait for app
//           -> fetch test code -> run Selenium tests in a Docker container (headless Chrome)
// Email   : test results are mailed to the person who made the push.
//           The address is read from the commit itself (git log), never hard-coded.
pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
        disableConcurrentBuilds()
        timeout(time: 30, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '20'))
    }

    triggers {
        githubPush()
    }

    environment {
        APP_REPO   = 'https://github.com/ahmad120-com/devops-assignment3-app.git'
        TEST_REPO  = 'https://github.com/ahmad120-com/devops-assignment3-tests.git'
        PROJECT    = 'a3'
        APP_URL    = 'http://3.24.81.226'
        TEST_IMAGE = 'a3-selenium-tests'
    }

    stages {
        stage('Fetch application code') {
            steps {
                git branch: 'main', url: "${APP_REPO}"
                script {
                    // who made the push: taken from the latest commit, not hard-coded
                    env.PUSHER_EMAIL = sh(script: "git log -1 --pretty=format:'%ae'", returnStdout: true).trim()
                    env.PUSHER_NAME  = sh(script: "git log -1 --pretty=format:'%an'", returnStdout: true).trim()
                    env.COMMIT_INFO  = sh(script: "git log -1 --pretty=format:'%h - %s'", returnStdout: true).trim()
                    echo "Commit by ${env.PUSHER_NAME} <${env.PUSHER_EMAIL}>: ${env.COMMIT_INFO}"
                }
            }
        }

        stage('Build & deploy application') {
            steps {
                sh 'docker compose -p ${PROJECT} up -d --build --remove-orphans'
            }
        }

        stage('Wait until app is up') {
            steps {
                sh '''
                    for i in $(seq 1 40); do
                        if curl -fs http://localhost/health; then
                            echo ""; echo "Application is up"; exit 0
                        fi
                        echo "Not ready yet ($i/40)..."; sleep 5
                    done
                    docker compose -p ${PROJECT} logs --tail=50
                    exit 1
                '''
            }
        }

        stage('Fetch test code') {
            steps {
                dir('selenium-tests') {
                    git branch: 'main', url: "${TEST_REPO}"
                }
            }
        }

        stage('Run Selenium tests (Docker, headless Chrome)') {
            steps {
                sh '''
                    rm -rf test-results && mkdir -p test-results
                    docker build -t ${TEST_IMAGE} selenium-tests
                    set +e
                    docker run --rm --network host --shm-size=1g \
                        -u $(id -u):$(id -g) \
                        -e BASE_URL=http://localhost \
                        -v "$WORKSPACE/test-results:/results" \
                        ${TEST_IMAGE}
                    echo "pytest exit code: $?"
                    set -e
                    test -f test-results/results.xml
                '''
            }
            post {
                always {
                    script {
                        def r = junit(testResults: 'test-results/results.xml', allowEmptyResults: true)
                        env.T_TOTAL = "${r.totalCount}"
                        env.T_PASS  = "${r.passCount}"
                        env.T_FAIL  = "${r.failCount}"
                        env.T_SKIP  = "${r.skipCount}"
                    }
                    archiveArtifacts artifacts: 'test-results/*', allowEmptyArchive: true
                }
            }
        }
    }

    post {
        always {
            script {
                def to = env.PUSHER_EMAIL ?: sh(script: "git log -1 --pretty=format:'%ae' || true", returnStdout: true).trim()
                def output = fileExists('test-results/pytest-output.txt') ? readFile('test-results/pytest-output.txt') : 'No test output (tests did not run).'
                output = output.replace('&', '&amp;').replace('<', '&lt;').replace('>', '&gt;')
                if (to) {
                    emailext(
                        to: to,
                        subject: "Selenium test results: ${currentBuild.currentResult} - ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                        mimeType: 'text/html',
                        attachmentsPattern: 'test-results/report.html,test-results/results.xml',
                        body: """
                            <p>Hi ${env.PUSHER_NAME ?: ''},</p>
                            <p>Your push to the application repository triggered the Jenkins pipeline.
                               The application was deployed and the Selenium tests were run in a Docker container (headless Chrome).</p>
                            <table border="1" cellpadding="6" cellspacing="0">
                              <tr><td><b>Build result</b></td><td>${currentBuild.currentResult}</td></tr>
                              <tr><td><b>Total tests</b></td><td>${env.T_TOTAL ?: '0'}</td></tr>
                              <tr><td><b>Passed</b></td><td>${env.T_PASS ?: '0'}</td></tr>
                              <tr><td><b>Failed</b></td><td>${env.T_FAIL ?: '0'}</td></tr>
                              <tr><td><b>Skipped</b></td><td>${env.T_SKIP ?: '0'}</td></tr>
                              <tr><td><b>Commit</b></td><td>${env.COMMIT_INFO ?: ''}</td></tr>
                              <tr><td><b>Application</b></td><td><a href="${APP_URL}">${APP_URL}</a></td></tr>
                              <tr><td><b>Build log</b></td><td><a href="${env.BUILD_URL}console">${env.BUILD_URL}console</a></td></tr>
                            </table>
                            <p>The full HTML test report and JUnit XML are attached.</p>
                            <h4>Test output</h4>
                            <pre style="font-size:12px">${output}</pre>
                        """
                    )
                    echo "Test results emailed to ${to}"
                } else {
                    echo 'Could not read the commit author email - no email sent.'
                }
            }
        }
        cleanup {
            sh 'docker image prune -f || true'
        }
    }
}
