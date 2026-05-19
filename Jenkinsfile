pipeline {
    agent any

    options {
        timestamps()
        buildDiscarder(logRotator(numToKeepStr: '10'))
    }

    triggers {
        // Запускать каждые 30 минут (опционально, можно убрать)
        cron('H/30 * * * *')
    }

    stages {
        stage('System Info') {
            steps {
                script {
                    echo "=========================================="
                    echo "Pipeline запущен на ноде: ${env.NODE_NAME}"
                    echo "Время запуска: ${new Date()}"
                    echo "=========================================="
                }
            }
        }

        stage('Disk Usage') {
            steps {
                script {
                    echo "\n========== СОСТОЯНИЕ ЖЕСТКИХ ДИСКОВ =========="
                }

                // Информация о разделах: размер, использовано, свободно, % использования
                sh '''
                    echo ""
                    echo "--- Использование дисковых разделов (df -hT) ---"
                    df -hT --exclude-type=tmpfs --exclude-type=devtmpfs --exclude-type=squashfs

                    echo ""
                    echo "--- Размеры блочных устройств (lsblk) ---"
                    lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINT,FSUSE%

                    echo ""
                    echo "--- Использование инодов (df -i) ---"
                    df -i --exclude-type=tmpfs --exclude-type=devtmpfs --exclude-type=squashfs
                '''
            }
        }

        stage('Top Memory Process') {
            steps {
                script {
                    echo "\n========== ПРОЦЕСС С МАКСИМАЛЬНЫМ ПОТРЕБЛЕНИЕМ ПАМЯТИ =========="

                    // Получаем процесс, потребляющий больше всего памяти (RSS)
                    def topProcess = sh(
                        script: '''
                            ps -eo pid,user,%mem,%cpu,rss,comm --sort=-rss --no-headers | head -n 1
                        ''',
                        returnStdout: true
                    ).trim()

                    def parts = topProcess.split(/\s+/)
                    if (parts.size() >= 6) {
                        def pid       = parts[0]
                        def user      = parts[1]
                        def memPct    = parts[2]
                        def cpuPct    = parts[3]
                        def rssKb     = parts[4] as Long
                        def procName  = parts[5..-1].join(' ')
                        def rssMb     = (rssKb / 1024).trunc(2)

                        echo "----------------------------------------"
                        echo "Название процесса : ${procName}"
                        echo "PID               : ${pid}"
                        echo "Пользователь      : ${user}"
                        echo "Использовано RAM  : ${rssMb} MB (${memPct}%)"
                        echo "Использовано CPU  : ${cpuPct}%"
                        echo "----------------------------------------"
                    } else {
                        echo "Не удалось распарсить вывод ps: ${topProcess}"
                    }

                    // Дополнительно: топ-5 процессов по памяти для контекста
                    echo "\n--- ТОП-5 процессов по использованию памяти ---"
                    sh '''
                        printf "%-8s %-12s %-6s %-6s %-10s %s\\n" "PID" "USER" "%MEM" "%CPU" "RSS(MB)" "COMMAND"
                        ps -eo pid,user,%mem,%cpu,rss,comm --sort=-rss --no-headers | head -n 5 | \
                        awk '{printf "%-8s %-12s %-6s %-6s %-10.2f %s\\n", $1, $2, $3, $4, $5/1024, $6}'
                    '''
                }
            }
        }
    }

    post {
        always {
            echo "\n=========================================="
            echo "Pipeline завершен со статусом: ${currentBuild.currentResult}"
            echo "=========================================="
        }
        failure {
            echo "Pipeline завершился с ошибкой. Проверьте логи выше."
        }
    }
}