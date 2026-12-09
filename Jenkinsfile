/*
 * ЛР № 1 (Jenkins), индивидуальное задание № 15:
 * уведомления о результате Pipeline с отдельными сообщениями
 * для состояний SUCCESS, FAILURE, UNSTABLE и ABORTED.
 *
 * Дополнительно (задание № 15 из части 2): контроль покрытия JaCoCo.
 * Порог задаётся параметром MIN_LINE_COVERAGE и проверяется в Maven
 * (jacoco:check, фаза verify). Если покрытие ниже порога — сборка FAILURE.
 */
pipeline {

    agent {
        label 'windows-java21-agent'
    }

    options {
        timestamps()
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '20'))
    }

    parameters {
        string(
            name: 'MIN_LINE_COVERAGE',
            defaultValue: '0.60',
            description: 'Минимальная доля покрытых строк (0.60 = 60%). Для негативного сценария укажите 0.99'
        )
        choice(
            name: 'SIMULATE',
            choices: ['NONE', 'UNSTABLE', 'FAILURE', 'ABORTED'],
            description: 'Имитация итогового статуса для демонстрации уведомлений (NONE = обычная сборка)'
        )
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Получение исходного кода из Git'
                checkout scm
            }
        }

        stage('Toolchain') {
            steps {
                bat 'java -version'
                bat 'mvn -version'
                bat 'git --version'
            }
        }

        stage('Build and Verify') {
            steps {
                echo "Порог покрытия строк: ${params.MIN_LINE_COVERAGE}"
                // Переменная окружения MIN_LINE_COVERAGE создаётся Jenkins из параметра.
                // Кавычки вокруг -D нужны, чтобы cmd не разбил аргумент по точкам.
                bat 'mvn -B -ntp clean verify "-Djacoco.minimum.line=%MIN_LINE_COVERAGE%"'
            }
        }

        stage('Generate Reports') {
            steps {
                bat 'mvn -B -ntp surefire-report:report-only'
                bat 'mvn -B -ntp jacoco:report'
            }
        }

        stage('Coverage Summary') {
            steps {
                // Читаем jacoco.csv и выводим итоговое покрытие строк в Console Output.
                powershell '''
                    $csv = 'target/site/jacoco/jacoco.csv'
                    if (-not (Test-Path $csv)) { Write-Host 'jacoco.csv отсутствует'; exit 0 }
                    $rows    = Import-Csv $csv
                    $missed  = ($rows | Measure-Object LINE_MISSED  -Sum).Sum
                    $covered = ($rows | Measure-Object LINE_COVERED -Sum).Sum
                    $total   = $missed + $covered
                    $pct     = if ($total -gt 0) { [math]::Round(100.0 * $covered / $total, 2) } else { 0 }
                    Write-Host "LINE coverage: $covered / $total = $pct %"
                    Write-Host "Порог (MIN_LINE_COVERAGE): $env:MIN_LINE_COVERAGE"
                '''
            }
        }

        // Служебный этап только для демонстрации уведомлений.
        stage('Simulate Status') {
            when {
                expression { params.SIMULATE != 'NONE' }
            }
            steps {
                script {
                    switch (params.SIMULATE) {
                        case 'UNSTABLE':
                            unstable('Имитация нестабильной сборки')
                            break
                        case 'FAILURE':
                            error('Имитация ошибки сборки')
                            break
                        case 'ABORTED':
                            echo 'Нажмите Stop (красный крестик) у этой сборки в течение 2 минут'
                            sleep time: 120, unit: 'SECONDS'
                            break
                    }
                }
            }
        }
    }

    post {
        always {
            junit(
                allowEmptyResults: true,
                testResults: 'target/surefire-reports/TEST-*.xml,target/failsafe-reports/TEST-*.xml'
            )
            archiveArtifacts(
                artifacts: 'target/surefire-reports/**,target/failsafe-reports/**,target/site/**',
                allowEmptyArchive: true
            )
        }

        success {
            archiveArtifacts(
                artifacts: 'target/task-manager-cicd-1.0.0.jar',
                fingerprint: true
            )
            notifyBuild('SUCCESS',
                'Сборка выполнена успешно: тесты пройдены, покрытие не ниже порога.')
        }

        failure {
            notifyBuild('FAILURE',
                'Сборка завершилась ошибкой: компиляция, тест или покрытие ниже порога. Изучите Console Output.')
        }

        unstable {
            archiveArtifacts(
                artifacts: 'target/task-manager-cicd-1.0.0.jar',
                allowEmptyArchive: true
            )
            notifyBuild('UNSTABLE',
                'Сборка нестабильна: есть предупреждения или проблемы в результатах тестирования.')
        }

        aborted {
            notifyBuild('ABORTED',
                'Сборка прервана вручную или по тайм-ауту. Результаты неполные.')
        }
    }
}

/*
 * Отдельное сообщение для каждого состояния.
 * Уведомление выводится в журнал, сохраняется в файл и архивируется.
 * Для реальной отправки добавьте mail / Telegram / Slack (см. комментарий ниже).
 */
def notifyBuild(String status, String text) {
    String icon = [SUCCESS: '[OK]', FAILURE: '[FAIL]', UNSTABLE: '[WARN]', ABORTED: '[STOP]'][status]
    String message = """\
${icon} Jenkins: ${env.JOB_NAME} #${env.BUILD_NUMBER}
Статус: ${status}
${text}
Ссылка: ${env.BUILD_URL}
Параметры: MIN_LINE_COVERAGE=${params.MIN_LINE_COVERAGE}, SIMULATE=${params.SIMULATE}
"""
    echo '=============== УВЕДОМЛЕНИЕ ==============='
    echo message
    echo '==========================================='

    writeFile file: "notification-${status}.txt", text: message, encoding: 'UTF-8'
    archiveArtifacts artifacts: "notification-${status}.txt", allowEmptyArchive: true

    // Пример отправки по e-mail (нужен настроенный SMTP в Manage Jenkins -> System):
    // mail to: 'student@example.com', subject: "${status}: ${env.JOB_NAME} #${env.BUILD_NUMBER}", body: message
}
