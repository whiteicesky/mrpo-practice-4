pipeline {
    agent any

    parameters {
        booleanParam(
            name: 'FORCE_FAILURE',
            defaultValue: false,
            description: 'Искусственно вызвать ошибку для проверки уведомления'
        )
    }

    environment {
        PROJECT_NAME = 'MRPO Practice 4'
        DEMO_ACCESS_KEY = credentials('demo-access-key')
    }

    stages {
        stage('Сборка') {
            steps {
                echo "Имитация сборки проекта: ${env.PROJECT_NAME}"
                echo "Номер сборки: ${env.BUILD_NUMBER}"

                sh 'ls -la'
            }
        }

        stage('Тестирование') {
            steps {
                echo 'Имитация тестирования приложения'

                script {
                    if (params.FORCE_FAILURE) {
                        error('Искусственная ошибка для проверки уведомления')
                    }
                }

                echo 'Тестирование пройдено'
            }
        }

        stage('Деплой на staging') {
            steps {
                echo 'Подготовка скриптов и имитация деплоя на staging'

                sh '''
                    chmod u+x deploy smoke-tests
                    ./deploy staging
                    ./smoke-tests
                '''
            }
        }

        stage('Проверка работоспособности') {
            steps {
                input message: 'Дымовые тесты завершены. Разрешить имитацию деплоя на production?',
                      ok: 'Разрешить'
            }
        }

        stage('Деплой на production') {
            steps {
                echo 'Имитация деплоя на production'
                sh './deploy production'
            }
        }
    }

    post {
        always {
            echo 'Конвейер завершён. Выполняется очистка рабочей области.'
        }

        success {
            echo 'Сборка успешно завершена.'
        }

        failure {
            echo 'Сборка завершилась с ошибкой.'

            mail(
                to: 'krabmozgoed@tutamail.com',
                subject: "${env.JOB_NAME} — сборка № ${env.BUILD_NUMBER} завершилась с ошибкой",
                body: "Проверьте вывод сборки: ${env.BUILD_URL}"
            )
        }

        cleanup {
            deleteDir()
        }
    }
}
