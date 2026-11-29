// Pipeline de testes unitarios dos microsservicos LinkeTinder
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
    }

    stages {
        stage('Preparar Ambiente') {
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

                            sh "mkdir -p '${ms}/build'"

                            // Construcao da imagem de testes
                            buildExitCode = sh(
                                returnStatus: true,
                                script: """
                                    docker build \
                                    -f Dockerfile.test \
                                    --build-arg MS_DIR=${ms} \
                                    -t ${imageName} .
                                """
                            )

                            // Execucao dos testes
                            if (buildExitCode == 0) {

                                testExitCode = sh(
                                    returnStatus: true,
                                    script: """
                                        docker run --rm \
                                          --name '${containerName}' \
                                          -v /var/run/docker.sock:/var/run/docker.sock \
                                          --volumes-from linketinder-jenkins \
                                          ${dockerEnvOptions} \
                                          -e "CI_WORKSPACE=${env.WORKSPACE}" \
                                          -e "CI_SERVICE=${ms}" \
                                          '${imageName}' \
                                          sh -c 'set +e; \
                                            ./gradlew test --rerun-tasks --no-daemon; \
                                            TEST_STATUS=\\$?; \
                                            mkdir -p "\\$CI_WORKSPACE/\\$CI_SERVICE/build"; \
                                            if [ -d /app/build ]; then \
                                              cp -a /app/build/. "\\$CI_WORKSPACE/\\$CI_SERVICE/build/" || COPY_STATUS=\\$?; \
                                            else \
                                              echo "ERRO: /app/build nao foi criado pelo Gradle"; COPY_STATUS=97; \
                                            fi; \
                                            if [ "\\$TEST_STATUS" -eq 0 ] && [ "\\${COPY_STATUS:-0}" -ne 0 ]; then TEST_STATUS=97; fi; \
                                            exit "\\$TEST_STATUS"'
                                    """
                                )

                            } else {
                                detalheFalha = "docker build terminou com codigo ${buildExitCode}"
                            }

                            // Leitura dos relatorios JUnit
                            def rawMetrics = sh(
                                returnStdout: true,
                                script: """
                                    python3 -c '
import glob
import xml.etree.ElementTree as ET

paths = glob.glob("${ms}/build/test-results/test/TEST-*.xml")

total = failures = errors = 0
duration = 0.0

for path in paths:
    root = ET.parse(path).getroot()

    total += int(root.attrib.get("tests", 0))
    failures += int(root.attrib.get("failures", 0))
    errors += int(root.attrib.get("errors", 0))
    duration += float(root.attrib.get("time", 0.0))

print(f"{total}|{failures + errors}|{duration:.2f}|{len(paths)}")
'
                                """
                            ).trim()

                            def metrics = rawMetrics.tokenize('|')

                            if (metrics.size() == 4) {
                                totalTestes = metrics[0].toInteger()
                                totalFalhas = metrics[1].toInteger()
                                tempoExecucao = metrics[2]
                                quantidadeRelatorios = metrics[3].toInteger()
                            }

                            // Determina o resultado individual do microsservico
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

                            // Publica os resultados no Jenkins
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

                            // Notificacao Slack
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
}