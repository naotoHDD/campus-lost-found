pipeline {
    agent { label 'campus-vm' }
    options { disableConcurrentBuilds() }
    triggers { githubPush() }

    stages {
        stage('Commit') {
            steps {
                script {
                    env.REVISION = sh(script: 'git rev-parse HEAD', returnStdout: true).trim()
                    env.COMMIT_REPORT = sh(script: 'git log -1 --format="%h | %an | %s"', returnStdout: true).trim()
                }
            }
        }
        stage('Tests et compilation Angular') {
            steps {
                dir('frontend') {
                    sh 'npm ci && npm test -- --watch=false && npm run build'
                }
            }
        }
        stage('Tests et compilation NestJS') {
            environment { JWT_SECRET = 'ci-only-secret-for-tests' }
            steps {
                dir('backend') {
                    sh '''#!/bin/sh
set -eu
db=$(docker run -d --rm -p 127.0.0.1::5432 -e POSTGRES_PASSWORD=test -e POSTGRES_DB=campus_test postgres:17)
trap 'docker rm -f "$db" >/dev/null 2>&1 || true' EXIT
port=$(docker port "$db" 5432/tcp | cut -d: -f2)
export DATABASE_URL="postgresql://postgres:test@127.0.0.1:$port/campus_test?schema=public"
npm ci
npx --no-install prisma generate
npx --no-install prisma validate
npm run lint
npm test
npm run test:e2e
npm run typecheck:integration
npm run prisma:deploy
npm run test:integration
npm run build
'''
                }
            }
        }
        stage('Déploiement et contrôle de santé') {
            steps {
                sh '''#!/bin/sh
set -eu
: "${CAMPUS_ENV_FILE:?Chemin absolu du docker/.env sur la VM}"
: "${CAMPUS_HEALTH_URL:?URL locale du proxy avec /health}"
: "${CAMPUS_RELEASES:?Répertoire persistant des versions sur la VM}"
mkdir -p "$CAMPUS_RELEASES"
release=$(mktemp -d "$CAMPUS_RELEASES/$REVISION.XXXXXX")
git archive "$REVISION" -o "$release/source.tar"
tar -xf "$release/source.tar" -C "$release"
rm "$release/source.tar"
cd "$release"
docker compose -p "${CAMPUS_COMPOSE_PROJECT:-docker}" --env-file "$CAMPUS_ENV_FILE" -f docker/compose.full.yml up --build -d
curl --silent --show-error --fail --retry 10 --retry-connrefused --retry-delay 3 "$CAMPUS_HEALTH_URL"
'''
            }
        }
    }
    post {
        always {
            emailext to: env.CAMPUS_REPORT_TO,
                subject: "[Campus Lost & Found] ${currentBuild.currentResult} • build #${env.BUILD_NUMBER}",
                body: """Résultat : ${currentBuild.currentResult}
Branche : ${env.GIT_BRANCH ?: 'indisponible'}
Commit : ${env.COMMIT_REPORT ?: 'indisponible'}
SHA : ${env.REVISION ?: 'indisponible'}
Étapes et journaux : ${env.BUILD_URL}
"""
        }
    }
}
