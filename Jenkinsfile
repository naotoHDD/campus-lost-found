String htmlText(String value) {
    return (value ?: 'Indisponible').replace('&', '&amp;').replace('<', '&lt;')
        .replace('>', '&gt;').replace('"', '&quot;').replace("'", '&#39;')
}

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
            post {
                success { script { env.ANGULAR_RESULT = 'Réussi' } }
                failure { script { env.ANGULAR_RESULT = 'Échec' } }
                aborted { script { env.ANGULAR_RESULT = 'Interrompu' } }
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
            post {
                success { script { env.NESTJS_RESULT = 'Réussi' } }
                failure { script { env.NESTJS_RESULT = 'Échec' } }
                aborted { script { env.NESTJS_RESULT = 'Interrompu' } }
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
            post {
                success { script { env.DEPLOY_RESULT = 'Réussi' } }
                failure { script { env.DEPLOY_RESULT = 'Échec' } }
                aborted { script { env.DEPLOY_RESULT = 'Interrompu' } }
            }
        }
    }
    post {
        always {
            script {
                def result = currentBuild.currentResult
                def headings = [SUCCESS: 'Déploiement réussi', FAILURE: 'Échec du build',
                                ABORTED: 'Build interrompu', UNSTABLE: 'Build instable']
                def heading = headings[result] ?: result
                def color = result == 'SUCCESS' ? '#176642' : (result == 'FAILURE' ? '#a32929' : '#735516')
                def stages = [
                    'Tests et compilation Angular': env.ANGULAR_RESULT,
                    'Tests et compilation NestJS': env.NESTJS_RESULT,
                    'Déploiement et contrôle de santé': env.DEPLOY_RESULT
                ]
                def rows = stages.collect { name, status ->
                    "<tr><td style='padding:6px 12px 6px 0'>${name}</td><td><strong>${status ?: 'Non exécuté ou sans résultat'}</strong></td></tr>"
                }.join('')
                emailext to: env.CAMPUS_REPORT_TO, mimeType: 'text/html',
                    subject: "[Campus Lost & Found] ${heading} • build #${env.BUILD_NUMBER}",
                    body: """<!doctype html><html lang="fr"><body style="font:16px Arial,sans-serif;color:#172d39">
<div style="max-width:600px;margin:auto;padding:20px;border-top:5px solid ${color}">
<p>Campus Lost &amp; Found · Build #${env.BUILD_NUMBER}</p>
<h2 style="color:${color}">${htmlText(heading)}</h2>
<p><strong>Branche</strong> · ${htmlText(env.GIT_BRANCH)}<br>
<strong>Commit</strong> · ${htmlText(env.COMMIT_REPORT)}<br>
<strong>SHA</strong> · ${htmlText(env.REVISION)}</p>
<table style="border-collapse:collapse"><tr><th align="left">Étape</th><th align="left">Résultat</th></tr>${rows}</table>
<p><a style="display:inline-block;background:#173f56;color:white;padding:10px 16px;text-decoration:none" href="${htmlText(env.BUILD_URL)}console">Ouvrir les logs Jenkins</a></p>
</div></body></html>"""
            }
        }
    }
}
