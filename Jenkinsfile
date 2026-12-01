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

    environment {
        SLACK_CHANNEL = '#testes_unitarios'
        DB_HOST = 'postgres'
        DB_PORT = '5432'
        DB_USER = 'postgres'
        DB_PASSWORD = 'postgres'
        DB_NAME = 'LinkeTinder_BD'
        DB_URL = 'jdbc:postgresql://postgres:5432/LinkeTinder_BD'
    }

    stages {
        stage('Preparar Banco de Dados') {
            steps {
                script {
                    sh "docker rm -f linketinder-postgres-test 2>/dev/null || true"

                    sh """
                        docker run -d \
                          --name linketinder-postgres-test \
                          -e POSTGRES_USER=${DB_USER} \
                          -e POSTGRES_PASSWORD=${DB_PASSWORD} \
                          -e POSTGRES_DB=${DB_NAME} \
                          postgres:15-alpine
                    """

                    sh """
                        echo "Aguardando PostgreSQL..."
                        until docker exec linketinder-postgres-test pg_isready -U ${DB_USER} -d ${DB_NAME} 2>/dev/null; do
                            echo "PostgreSQL ainda nao esta pronto. Aguardando 2s..."
                            sleep 2
                        done
                        echo "PostgreSQL esta pronto."
                    """

                    sh """
                        docker cp BancoDeDados/LinkeTinder_BD.sql linketinder-postgres-test:/tmp/LinkeTinder_BD.sql
                        docker exec linketinder-postgres-test \
                          psql -U ${DB_USER} -d ${DB_NAME} -f /tmp/LinkeTinder_BD.sql
                        echo "Schema aplicado com sucesso."
                    """
                }
            }
        }

        stage('Selecionar Microsservico') {
            steps {
                script {
                    def allServices = [
                        'ms-cadastro',
                        'ms-vagas',
                        'ms-competencias',
                        'ms-emails',
                        'ms-curtidas-matches'
                    ]

                    def selectedServices = params.MICROSSERVICO == 'TODOS'
                        ? allServices.findAll { fileExists(it) }
                        : [params.MICROSSERVICO].findAll { fileExists(it) }

                    if (selectedServices.isEmpty()) {
                        error('Nenhum microsservico valido foi encontrado para teste.')
                    }

                    env.TARGET_SERVICES = selectedServices.join(',')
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
                    def dockerEnvNames = [
                        'DOCKER_HOST',
                        'DOCKER_TLS_VERIFY',
                        'DOCKER_CERT_PATH',
                        'DOCKER_TLS_CERTDIR',
                        'TESTCONTAINERS_HOST_OVERRIDE',
                        'TESTCONTAINERS_DOCKER_SOCKET_OVERRIDE'
                    ]

                    def dockerEnvOptions = dockerEnvNames.collect { key ->
                        def value = env[key]
                        value?.trim() ? "--env ${key}='${value}'" : ''
                    }.findAll { it }.join(' ')

                    for (String serviceName : env.TARGET_SERVICES.split(',')) {
                        def ms = serviceName.trim()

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

                            String tempoExecucao = '0.00'
                            String statusTexto = 'SUCESSO'
                            String detalheFalha = ''

                            sh """
                                rm -rf '${ms}/build' '${diretorioBuild}/build'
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
                                        mkdir -p "$CI_WORKSPACE/$CI_SERVICE/build"; \
                                        if [ -d /app/build ]; then \
                                          cp -a /app/build/. "$CI_WORKSPACE/$CI_SERVICE/build/" || COPY_STATUS=$?; \
                                        else \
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
                                    .replace('DOCKER_ENV_OPTIONS', dockerEnvOptions)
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

                            def caminhosXml = sh(
                                returnStdout: true,
                                script: """
                                    find '${ms}/build/test-results/test' \
                                      -maxdepth 1 \
                                      -type f \
                                      -name 'TEST-*.xml' \
                                      -print 2>/dev/null | sort || true
                                """
                            ).trim()

                            def arquivosXml = caminhosXml
                                ? caminhosXml.readLines()
                                : []

                            arquivosXml.each { caminho ->
                                def conteudo = readFile(file: caminho)

                                def matcherRaiz = java.util.regex.Pattern
                                    .compile('<testsuite\\\\b([^>]*)>')
                                    .matcher(conteudo)

                                if (matcherRaiz.find()) {
                                    def atributos = matcherRaiz.group(1)

                                    def obterAtributo = { String nome ->
                                        def padrao = java.util.regex.Pattern.compile(
                                            "\\\\b" +
                                            java.util.regex.Pattern.quote(nome) +
                                            "=\\"([^\\"]*)\\""
                                        )

                                        def matcher = padrao.matcher(atributos)

                                        matcher.find()
                                            ? matcher.group(1)
                                            : '0'
                                    }

                                    totalTestes += obterAtributo('tests').toInteger()

                                    totalFalhas += obterAtributo('failures').toInteger()
                                    totalFalhas += obterAtributo('errors').toInteger()

                                    tempoExecucao = (
                                        tempoExecucao.toDouble() +
                                        obterAtributo('time').toDouble()
                                    ).toString()
                                }
                            }

                            quantidadeRelatorios = arquivosXml.size()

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
                try {
                    sh "docker stop linketinder-postgres-test 2>/dev/null || true"
                    sh "docker rm linketinder-postgres-test 2>/dev/null || true"
                } catch (Exception e) {
                    echo "Nao foi possivel remover container postgres: ${e.message}"
                }
            }
        }
    }
}