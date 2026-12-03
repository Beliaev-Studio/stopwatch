/*
 * master archives the release. Its rocket promotes that build by number in a separate run.
 * A standalone [deploy-prod] line in the built master commit deploys the same artifact immediately.
 * Production checks the live build under the deployment lock. ROLLBACK permits an older release.
 * Successful releases tag the artifact's commit as prod-YYYY-MM-DD-HHMM (UTC).
 *
 * Requires Docker Pipeline, Copy Artifact, Badge, Build With Parameters, Lockable Resources,
 * SSH Agent, Credentials Binding, Git and Workspace Cleanup.
 */

// Runs build and deployment commands with Node.js, PHP, Composer and SSH.
def insideCi(Closure body) {
  def image = sh(returnStdout: true, script: 'docker build --quiet ci').trim()
  docker.image(image).inside('-u root:root') {
    try {
      body()
    } finally {
      // Files created by root must stay removable by the Jenkins agent.
      sh 'chown -R "$(stat -c %u:%g .)" .'
    }
  }
}

def isProductionBranch() {
  return env.BRANCH_NAME == 'master' && !env.CHANGE_ID && !env.TAG_NAME
}

// Called with the deployment lock held and the project's SSH credentials active.
def deploySelectedArtifact() {
  def live = sh(returnStdout: true, script: '''
    ssh -o UserKnownHostsFile="$KNOWN_HOSTS" -o StrictHostKeyChecking=yes "$DEPLOY_HOST" sh -s -- "$LIVE_RELEASE" <<'REMOTE'
set -eu
if [ -e "$1" ] || [ -L "$1" ]; then
  test -d "$1" && test -x "$1" || exit 1
  # Releases deployed before Jenkins started writing REVISION have no recorded build number.
  if [ ! -e "$1/REVISION" ] && [ ! -L "$1/REVISION" ]; then exit 0; fi
  grep '^build=' "$1/REVISION" || { echo "Cannot read build from $1/REVISION" >&2; exit 1; }
fi
REMOTE
  ''').trim()
  if (live) {
    def prefix = 'build=' + env.BUILD_TAG.replaceFirst(/[0-9]+$/, '')
    if (!live.startsWith(prefix) || !(live.substring(prefix.length()) ==~ /[1-9][0-9]*/)) {
      error 'Номер текущей сборки на проде не распознан.'
    }
    def liveBuild = live.substring(prefix.length()).toLong()
    if (env.SOURCE_BUILD.toLong() < liveBuild && !params.ROLLBACK) {
      error "На проде сборка #${liveBuild}. Для отката на #${env.SOURCE_BUILD} включите ROLLBACK."
    }
  }
  sh './deploy.sh "$ARTIFACT"'
}

def autoDeployProduction = false

pipeline {
  agent none
  options {
    buildDiscarder(logRotator(numToKeepStr: '30'))
    copyArtifactPermission('/Stopwatch/master')
  }
  parameters {
    string(name: 'DEPLOY_BUILD', defaultValue: '', trim: true,
      description: 'Номер сборки master для выкладки на прод. Пусто — обычная сборка.')
    booleanParam(name: 'ROLLBACK', defaultValue: false,
      description: 'Разрешить выкладку сборки старше текущей на проде.')
  }
  environment {
    // vistro-26 (Hosts/Vistro/bootstrap.sh), shared with CRM_GF, BPM and DSystem.
    DEPLOY_HOST             = 'deploy@78.155.197.111'
    SSH_CREDENTIALS         = 'c98cafdc-9af0-4637-b970-6cc7f2305852'
    GITHUB_CREDENTIALS      = '41394514-a0a8-4ddb-a12c-b85aff8a2777'
    LIVE_RELEASE            = '/var/www/production/stopwatch.vistro.ru/current'
    ARTIFACT                = 'stopwatch.vistro.ru.tar.gz'
  }
  stages {
    stage('Build') {
      when {
        beforeAgent true
        expression { !params.DEPLOY_BUILD }
      }
      agent any
      stages {
        stage('Package') {
          steps {
            script {
              // Read only the built commit, not earlier messages in the changelog.
              def commitMessage = sh(returnStdout: true, script: 'git -c safe.directory="$WORKSPACE" log -1 --format=%B "$GIT_COMMIT"')
              // Only a line of its own counts as a production marker.
              autoDeployProduction = isProductionBranch() && (commitMessage =~ /(?m)^\s*\[deploy-prod\]\s*$/).find()
              currentBuild.description = env.GIT_COMMIT.take(8)
              if (autoDeployProduction) {
                currentBuild.description += ' [deploy-prod]'
              }
              insideCi {
                // gulp minifies style.css and the images in place, polymer build writes build/default.
                // Node 22 loads the ESM gulpfile through require(), which fails on its top-level await.
                sh '''
                  npm ci --no-audit --no-fund
                  NODE_OPTIONS=--no-experimental-require-module npx gulp publish
                  npx polymer build
                  test -s build/default/index.html
                  cp nginx.conf build/default/nginx.conf
                  printf 'commit=%s\\nbuild=%s\\n' "$GIT_COMMIT" "$BUILD_TAG" > build/default/REVISION
                  chmod 600 build/default/REVISION
                  tar -czf "$ARTIFACT" -C build/default .
                '''
              }
            }
            script {
              if (isProductionBranch()) {
                archiveArtifacts artifacts: env.ARTIFACT, fingerprint: true
                if (autoDeployProduction) {
                  stash name: 'artifact', includes: env.ARTIFACT
                } else {
                  addBadge(
                    icon: 'symbol-rocket-outline plugin-ionicons-api',
                    text: 'Выложить на прод',
                    link: "${env.JOB_URL}parambuild/?DEPLOY_BUILD=${env.BUILD_NUMBER}"
                  )
                }
              }
            }
          }
        }
      }
      post {
        always {
          cleanWs()
        }
      }
    }
    stage('Production') {
      when {
        beforeAgent true
        expression { params.DEPLOY_BUILD || autoDeployProduction }
      }
      agent any
      steps {
        script {
          def sourceBuild = params.DEPLOY_BUILD ?: env.BUILD_NUMBER
          if (!isProductionBranch() || !(sourceBuild ==~ /[1-9][0-9]*/)) {
            error 'Для выкладки укажите положительный номер сборки в задании master.'
          }
          if (params.DEPLOY_BUILD) {
            copyArtifacts projectName: "/${env.JOB_NAME}", selector: specific(sourceBuild), filter: env.ARTIFACT
            currentBuild.displayName = "#${env.BUILD_NUMBER} → прод #${sourceBuild}"
          } else {
            unstash 'artifact'
          }

          def revision = sh(returnStdout: true, script: 'tar -xzOf "$ARTIFACT" ./REVISION').readLines()
          def commitLine = revision.find { it ==~ /commit=[0-9a-f]{40}/ }
          def sourceTag = env.BUILD_TAG.replaceFirst(/-[0-9]+$/, "-${sourceBuild}")
          if (revision.size() != 2 || !commitLine || !revision.contains('build=' + sourceTag)) {
            error "REVISION архива не соответствует сборке #${sourceBuild}."
          }
          env.SOURCE_BUILD = sourceBuild
          env.SOURCE_COMMIT = commitLine.substring('commit='.length())
          currentBuild.description = "Сборка #${sourceBuild} · ${env.SOURCE_COMMIT.take(8)}"
          // Use the deploy script and CI image belonging to the selected artifact.
          sh 'git checkout --detach "$SOURCE_COMMIT"'
          // Older release archives predate the project's build image.
          sh 'if [ ! -f ci/Dockerfile ]; then git restore --source="$GIT_COMMIT" --worktree -- ci/Dockerfile; fi'
          sh 'git restore --source="$GIT_COMMIT" --worktree -- deploy.known_hosts'
        }
        lock('stopwatch-deploy') {
          script {
            // One timestamp names both the release directory on the server and the git tag.
            def now = sh(returnStdout: true, script: "date -u '+%Y%m%d%H%M%S prod-%Y-%m-%d-%H%M'").trim().split(' ')
            def releaseId = now[0]
            def tag = now[1]
            withEnv(["RELEASE_ID=${releaseId}"]) {
              insideCi {
                sshagent(credentials: [env.SSH_CREDENTIALS]) {
                  withEnv(["KNOWN_HOSTS=${env.WORKSPACE}/deploy.known_hosts"]) {
                    deploySelectedArtifact()
                  }
                }
              }
            }

            // The release is already live, so a failed tag push must not fail the build.
            catchError(buildResult: 'UNSTABLE', stageResult: 'UNSTABLE', message: "Could not push tag ${tag}") {
              withCredentials([gitUsernamePassword(credentialsId: env.GITHUB_CREDENTIALS)]) {
                sh """
                  git -c user.name=Jenkins -c user.email=jenkins@vistro.ru tag -a '${tag}' "\$SOURCE_COMMIT" \\
                    -m 'Production release ${releaseId} (UTC)' -m "Build: \$BUILD_URL" -m "Artifact: #\$SOURCE_BUILD"
                  git push https://github.com/Beliaev-Studio/stopwatch.git 'refs/tags/${tag}'
                """
              }
              currentBuild.description = "${currentBuild.description} → ${tag}"
            }
          }
        }
      }
      post {
        always {
          cleanWs()
        }
      }
    }
  }
}
