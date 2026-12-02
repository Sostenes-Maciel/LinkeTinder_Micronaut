pipeline {
    agent any

    parameters {
        choice(
            name: 'MICROSSERVICO',
            choices: [
                'TODOS',
                'ms-cadastro',
                'ms-vagas',
                'ms-competencias',
                'ms-emails',
                'ms-curtidas-matches'
            ],
            description: 'Selecione o microsservico alvo ou TODOS para executar toda a suite'
        )
    }

    triggers {
            pollSCM('H/5 * * * *')
        }

    environment {
        SLACK_CHANNEL = '#testes_unitarios'
        DB_USER = 'postgres'
        DB_PASSWORD = 'postgres'
        DB_NAME = 'LinkeTinder_BD'
        DB_URL = 'jdbc:postgresql://postgres:5432/LinkeTinder_BD'
    }

    stages {
        stage('Preparar Banco de Dados') {
            steps {
                script {
                    sh 'docker rm -f linketinder-postgres-test 2>/dev/null || true'

                    def postgresStart = sh(
                        returnStatus: true,
                        script: """
                            docker run -d \
                              --name linketinder-postgres-test \
                              -e POSTGRES_USER=${env.DB_USER} \
                              -e POSTGRES_PASSWORD=${env.DB_PASSWORD} \
                              -e POSTGRES_DB=${env.DB_NAME} \
                              postgres:15-alpine
                        """
                    )

                    if (postgresStart != 0) {
                        error('Nao foi possivel iniciar o container PostgreSQL.')
                    }

                    env.POSTGRES_SUBIDO = 'true'

                    timeout(time: 2, unit: 'MINUTES') {
                        sh """
                            echo "Aguardando PostgreSQL..."

                            until docker exec linketinder-postgres-test \
                                pg_isready -U ${env.DB_USER} -d ${env.DB_NAME} 2>/dev/null; do
                                echo "PostgreSQL ainda nao esta pronto. Aguardando 2s..."
                                sleep 2
                            done

                            echo "PostgreSQL esta pronto."
                        """
                    }

                    sh """
                        docker cp BancoDeDados/LinkeTinder_BD.sql \
                            linketinder-postgres-test:/tmp/LinkeTinder_BD.sql

                        docker exec linketinder-postgres-test \
                            psql -U ${env.DB_USER} \
                            -d ${env.DB_NAME} \
                            -f /tmp/LinkeTinder_BD.sql

                        if [ -f BancoDeDados/Migracao_Recrutador.sql ]; then
                            docker cp BancoDeDados/Migracao_Recrutador.sql \
                                linketinder-postgres-test:/tmp/Migracao_Recrutador.sql

                            docker exec linketinder-postgres-test \
                                psql -U ${env.DB_USER} \
                                -d ${env.DB_NAME} \
                                -f /tmp/Migracao_Recrutador.sql
                        fi

                        echo "Schema aplicado com sucesso."
                    """
                }
            }
        }

        stage('Selecionar Microsservico') {
            steps {
                script {
                    def servicosSelecionados

                    if (params.MICROSSERVICO == 'TODOS') {
                        def todosServicos = [
                            'ms-cadastro',
                            'ms-vagas',
                            'ms-competencias',
                            'ms-emails',
                            'ms-curtidas-matches'
                        ]

                        servicosSelecionados = todosServicos.findAll {
                            fileExists(it)
                        }
                    } else {
                        servicosSelecionados = [
                            params.MICROSSERVICO
                        ].findAll {
                            fileExists(it)
                        }
                    }

                    if (servicosSelecionados.isEmpty()) {
                        error('Nenhum microsservico valido foi encontrado para teste.')
                    }

                    env.TARGET_SERVICES = servicosSelecionados.join(',')

                    echo "Microsservicos selecionados para teste: ${env.TARGET_SERVICES}"
                }
            }
        }

        stage('Validar Ambiente Docker') {
            steps {
                script {
                    sh '''
                        set -eu

                        echo "Verificando socket Docker..."
                        test -S /var/run/docker.sock
                        echo "Socket encontrado."

                        echo "Verificando Docker Engine..."
                        docker version
                        docker info

                        echo "Verificando container Jenkins..."
                        docker inspect linketinder-jenkins >/dev/null 2>&1

                        echo "Ambiente Docker validado."
                    '''
                }
            }
        }

        stage('Executar Testes Unitarios nos Containers') {
            steps {
                script {
                    def dockerEnvOptions = ""

                    if (env.DOCKER_HOST) {
                        dockerEnvOptions += "--env DOCKER_HOST='${env.DOCKER_HOST}' "
                    }

                    if (env.DOCKER_TLS_VERIFY) {
                        dockerEnvOptions += "--env DOCKER_TLS_VERIFY='${env.DOCKER_TLS_VERIFY}' "
                    }

                    if (env.DOCKER_CERT_PATH) {
                        dockerEnvOptions += "--env DOCKER_CERT_PATH='${env.DOCKER_CERT_PATH}' "
                    }

                    if (env.DOCKER_TLS_CERTDIR) {
                        dockerEnvOptions += "--env DOCKER_TLS_CERTDIR='${env.DOCKER_TLS_CERTDIR}' "
                    }

                    if (env.TESTCONTAINERS_HOST_OVERRIDE) {
                        dockerEnvOptions += "--env TESTCONTAINERS_HOST_OVERRIDE='${env.TESTCONTAINERS_HOST_OVERRIDE}' "
                    }

                    if (env.TESTCONTAINERS_DOCKER_SOCKET_OVERRIDE) {
                        dockerEnvOptions += "--env TESTCONTAINERS_DOCKER_SOCKET_OVERRIDE='${env.TESTCONTAINERS_DOCKER_SOCKET_OVERRIDE}' "
                    }

                    def servicos = env.TARGET_SERVICES.split(',')

                    for (int i = 0; i < servicos.size(); i++) {
                        def ms = servicos[i].trim()

                        stage("Testes - ${ms}") {
                            def imageName = "linketinder-${ms}-test"
                            def containerName = "jenkins-test-${ms}-${env.BUILD_NUMBER}"

                            def diretorioBuild = ms == 'ms-emails'
                                ? 'ms-emails/ms-emails'
                                : ms

                            def dataHora = new Date().format(
                                'dd/MM/yyyy HH:mm:ss',
                                TimeZone.getTimeZone('America/Sao_Paulo')
                            )

                            int buildExitCode = 0
                            int testExitCode = 0
                            int totalTestes = 0
                            int totalFalhas = 0
                            int quantidadeRelatorios = 0

                            double duracaoTotal = 0.0

                            String tempoExecucao = '0.00'
                            String statusTexto = 'SUCESSO'
                            String detalheFalha = ''

                            sh """
                                rm -rf '${ms}/build'

                                if [ '${diretorioBuild}' != '${ms}' ]; then
                                    rm -rf '${diretorioBuild}/build'
                                fi

                                mkdir -p '${ms}/build'
                            """

                            echo "Diretorio utilizado na construcao: ${diretorioBuild}"

                            buildExitCode = sh(
                                returnStatus: true,
                                script: """
                                    docker build \
                                      -f Dockerfile.test \
                                      --build-arg MS_DIR=${diretorioBuild} \
                                      -t ${imageName} .
                                """
                            )

                            if (buildExitCode == 0) {
                                def testScript = '''
                                    docker run --rm \
                                      --name 'CONTAINER_NAME' \
                                      -v /var/run/docker.sock:/var/run/docker.sock \
                                      --volumes-from linketinder-jenkins \
                                      --link linketinder-postgres-test:postgres \
                                      DOCKER_ENV_OPTIONS \
                                      -e "CI_WORKSPACE=CI_WORKSPACE_VAL" \
                                      -e "CI_SERVICE=CI_SERVICE_VAL" \
                                      -e "DB_URL=DB_URL_VAL" \
                                      -e "DB_USER=DB_USER_VAL" \
                                      -e "DB_PASSWORD=DB_PASSWORD_VAL" \
                                      -e "DB_NAME=DB_NAME_VAL" \
                                      'IMAGE_NAME' \
                                      sh -c 'set +e; \
                                        ./gradlew test --rerun-tasks --no-daemon; \
                                        TEST_STATUS=$?; \
                                        COPY_STATUS=0; \
                                        mkdir -p "$CI_WORKSPACE/$CI_SERVICE/build" || COPY_STATUS=$?; \
                                        if [ "$COPY_STATUS" -eq 0 ] && [ -d /app/build ]; then \
                                          cp -a /app/build/. "$CI_WORKSPACE/$CI_SERVICE/build/" || COPY_STATUS=$?; \
                                        elif [ ! -d /app/build ]; then \
                                          echo "ERRO: /app/build nao foi criado pelo Gradle"; \
                                          COPY_STATUS=97; \
                                        fi; \
                                        if [ "$TEST_STATUS" -eq 0 ] && [ "$COPY_STATUS" -ne 0 ]; then \
                                          TEST_STATUS=97; \
                                        fi; \
                                        exit "$TEST_STATUS"'
                                '''

                                testScript = testScript
                                    .replace('CONTAINER_NAME', containerName)
                                    .replace('DOCKER_ENV_OPTIONS', dockerEnvOptions.trim())
                                    .replace('CI_WORKSPACE_VAL', env.WORKSPACE)
                                    .replace('CI_SERVICE_VAL', ms)
                                    .replace('DB_URL_VAL', env.DB_URL)
                                    .replace('DB_USER_VAL', env.DB_USER)
                                    .replace('DB_PASSWORD_VAL', env.DB_PASSWORD)
                                    .replace('DB_NAME_VAL', env.DB_NAME)
                                    .replace('IMAGE_NAME', imageName)

                                testExitCode = sh(
                                    returnStatus: true,
                                    script: testScript
                                )
                            } else {
                                detalheFalha = "docker build terminou com codigo ${buildExitCode}"
                            }

                            def caminhosRelatoriosTexto = sh(
                                returnStdout: true,
                                script: """
                                    find '${ms}/build/test-results/test' \
                                        -maxdepth 1 \
                                        -type f \
                                        -name 'TEST-*.xml' \
                                        -print 2>/dev/null || true
                                """
                            ).trim()

                            def caminhosRelatorios = caminhosRelatoriosTexto
                                ? caminhosRelatoriosTexto.readLines()
                                : []

                            def extrairAtributo = { String tag, String nome ->
                                String marcador = nome + '="'

                                int inicio = tag.indexOf(marcador)

                                if (inicio < 0) {
                                    return '0'
                                }

                                inicio += marcador.length()

                                int fim = tag.indexOf('"', inicio)

                                if (fim < 0) {
                                    return '0'
                                }

                                return tag.substring(inicio, fim)
                            }

                            caminhosRelatorios.each { caminho ->
                                def conteudo = readFile(file: caminho)

                                int posicao = 0
                                boolean encontrouSuite = false

                                while (true) {
                                    int inicioSuite = conteudo.indexOf('<testsuite', posicao)

                                    if (inicioSuite < 0) {
                                        break
                                    }

                                    int depoisNome = inicioSuite + 10

                                    if (depoisNome < conteudo.length()) {
                                        String proximoCaractere = conteudo.substring(
                                            depoisNome,
                                            depoisNome + 1
                                        )

                                        if (!(proximoCaractere in [' ', '\t', '\r', '\n', '>'])) {
                                            posicao = depoisNome
                                            continue
                                        }
                                    }

                                    int fimTag = conteudo.indexOf('>', depoisNome)

                                    if (fimTag < 0) {
                                        break
                                    }

                                    String tag = conteudo.substring(inicioSuite, fimTag + 1)

                                    encontrouSuite = true

                                    totalTestes += extrairAtributo(
                                        tag,
                                        'tests'
                                    ).toInteger()

                                    totalFalhas += extrairAtributo(
                                        tag,
                                        'failures'
                                    ).toInteger()

                                    totalFalhas += extrairAtributo(
                                        tag,
                                        'errors'
                                    ).toInteger()

                                    duracaoTotal += extrairAtributo(
                                        tag,
                                        'time'
                                    ).toDouble()

                                    posicao = fimTag + 1
                                }

                                if (encontrouSuite) {
                                    quantidadeRelatorios++
                                }
                            }

                            tempoExecucao = String.format(
                                java.util.Locale.US,
                                "%.2f",
                                duracaoTotal
                            )

                            if (buildExitCode != 0 ||
                                testExitCode != 0 ||
                                totalFalhas > 0 ||
                                quantidadeRelatorios == 0) {

                                statusTexto = 'FALHA'

                                if (!detalheFalha) {
                                    if (testExitCode != 0) {
                                        detalheFalha = "gradle test terminou com codigo ${testExitCode}"
                                    } else if (quantidadeRelatorios == 0) {
                                        detalheFalha = 'nenhum relatorio JUnit XML foi encontrado no workspace'
                                    } else {
                                        detalheFalha = "${totalFalhas} falha(s)/erro(s) reportado(s) pelo JUnit"
                                    }
                                }
                            }

                            junit(
                                allowEmptyResults: true,
                                testResults: "${ms}/build/test-results/test/TEST-*.xml"
                            )

                            def falhasTexto = quantidadeRelatorios > 0
                                ? "${totalFalhas}"
                                : 'N/D'

                            def relatorio = """
                                Relatorio de Testes Unitarios - LinkeTinder
                                -------------------------------------------
                                Status: ${statusTexto}
                                Microsservico: ${ms}
                                Data e Hora: ${dataHora}
                                Tempo de Execucao: ${tempoExecucao}s
                                Numero de Testes: ${totalTestes}
                                Numero de Falhas: ${falhasTexto}
                                Relatorios JUnit XML: ${quantidadeRelatorios}
                                Detalhe: ${detalheFalha ?: 'Execucao concluida sem falhas.'}
                                Build Jenkins: #${env.BUILD_NUMBER}
                            """.stripIndent().trim()

                            echo relatorio

                            try {
                                slackSend(
                                    channel: env.SLACK_CHANNEL,
                                    color: statusTexto == 'SUCESSO' ? 'good' : 'danger',
                                    message: relatorio
                                )
                            } catch (Exception e) {
                                echo "Aviso: Slack indisponivel (${e.message}). Relatorio mantido no log."
                            }

                            if (statusTexto == 'FALHA') {
                                catchError(
                                    buildResult: 'FAILURE',
                                    stageResult: 'FAILURE'
                                ) {
                                    error("Falha nos testes de ${ms}: ${detalheFalha}")
                                }
                            }
                        }
                    }
                }
            }
        }
    }

    post {
        always {
            script {
                if (env.POSTGRES_SUBIDO == 'true') {
                    echo 'Removendo container PostgreSQL...'
                    sh 'docker rm -f linketinder-postgres-test 2>/dev/null || true'
                }
            }
        }
    }
}