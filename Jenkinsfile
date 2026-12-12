
pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
        timestamps()
    }

    stages {
        stage('저장소 받기') {
            steps {
                checkout scm
            }
        }

        stage('환경 파일 배치') {
            steps {
                withCredentials([
                    file(
                        credentialsId: 'research-backend-env',
                        variable: 'ENV_FILE'
                    )
                ]) {
                    sh '''
                        set +x
                        set -eu

                        cp "$ENV_FILE" .env
                        chmod 600 .env
                        test -s .env
                    '''
                }
            }
        }

        stage('이미지 빌드와 실행') {
            steps {
                sh '''
                    set -eu

                    docker compose up -d --build
                    docker compose ps
                '''
            }
        }

        stage('동작 확인') {
            steps {
                sh '''
                    set -eu

                    sleep 25

                    for i in $(seq 1 12); do
                        RESPONSE=$(curl -fsS \
                          --max-time 5 \
                          http://host.docker.internal:8080/api/health \
                          2>/dev/null || true)

                        if printf '%s' "$RESPONSE" | \
                          grep -Eq '"status"[[:space:]]*:[[:space:]]*"ok"'; then
                            echo "배포 성공: health status ok"
                            exit 0
                        fi

                        echo "서버 시작 대기 중: $i / 12"
                        sleep 5
                    done

                    echo "배포 확인 실패"
                    exit 1
                '''
            }
        }
    }

    post {
        success {
            echo 'Jenkins 로컬 배포 완료'
        }

        failure {
            echo '배포 실패: Console Output을 확인하세요.'

            sh '''
                docker compose ps || true
            '''
        }

        cleanup {
            sh '''
                rm -f .env
            '''
        }
    }
}