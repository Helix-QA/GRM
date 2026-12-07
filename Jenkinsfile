// ---------------------------------------------------------------------------
// Allure: каждый этап записывается как шаг отчета (статус, время, ошибка, вложения).
// В post { always } из шагов собирается allure-results/*-result.json и публикуется отчет.
// ---------------------------------------------------------------------------
@groovy.transform.Field def allureSteps = []
@groovy.transform.Field def allureCurrentAttachments = []

// Выполняет действие и записывает его как шаг Allure (passed/failed + время + текст ошибки)
def allureStep(String name, Closure body) {
    long start = System.currentTimeMillis()
    allureCurrentAttachments = []
    try {
        body()
        allureSteps << [name: name, status: 'passed', stage: 'finished', start: start, stop: System.currentTimeMillis(),
                        attachments: allureCurrentAttachments]
    } catch (e) {
        allureSteps << [name: name, status: 'failed', stage: 'finished', start: start, stop: System.currentTimeMillis(),
                        statusDetails: [message: "${e.getMessage()}".toString()],
                        attachments: allureCurrentAttachments]
        throw e
    }
}

// Текстовое вложение к текущему шагу (например, ответ ГРМ)
def allureAttach(String name, String text) {
    String file = "${UUID.randomUUID().toString()}-attachment.txt"
    writeFile file: "allure-results/${file}", text: (text ?: ''), encoding: 'UTF-8'
    allureCurrentAttachments << [name: name, source: file, type: 'text/plain']
}

pipeline {
    agent { label "OneS" }
    environment {
        PASSWORD = credentials('grm_pass')
    }
    stages {
        stage("Подготовка данных"){
            steps{
                script{
                    dir('allure-results') { deleteDir() }
                    currentBuild.displayName = "#${BUILD_NUMBER} – ${params.nameProduct}"
                    allureStep('Подготовка данных') {
                        if (params.nameProduct.contains('fitnessCorp')){
                            env.applicationId = "ff8080818114016801822509d75d0029"
                            env.folderProduct = "Фитнес клуб КОРП"

                        } else if (params.nameProduct.contains('SpaSalon3')) {
                            env.applicationId = "ff808081811401680182257b91c0002d"
                            env.folderProduct = "SPA - Салон"

                        } else if (params.nameProduct.contains('salon30')){
                            env.applicationId = "ff8080817ccbb453017d0ee91ffe000d"
                            env.folderProduct = "Салон красоты"

                        } else {
                            error "Неизвестный продукт: ${params.nameProduct}"
                        }
                    }
                }
            }
       }
        stage('Получение предподписанной ссылки') {
            steps {
                script {
                    allureStep('Получение предподписанной ссылки') {
                        env.foldercf = "D:\\РЕЛИЗЫ\\${folderProduct}\\cf"
                        def requestParams = [
                            "applicationId": "${env.applicationId}",
                            "name": "${params.version}",
                            "filename": "1Cv8.dt",
                            "releaseDate": new java.text.SimpleDateFormat("yyyy-MM-dd'T'HH:mm:ss.SSS").format(new Date())
                        ]
                        def jsonBody = groovy.json.JsonOutput.toJson(requestParams)
                        echo "Request Body: ${jsonBody}"
                        try {
                            def response = httpRequest(
                                url: 'https://1capp.link.1c.ru/1capp-ecw-admin/hs/ECWConfPublication/v1/getPresignedUrl',
                                httpMode: 'GET',
                                contentType: 'APPLICATION_JSON',
                                requestBody: jsonBody,
                                customHeaders: [[name: 'Authorization', value: 'Basic ' + PASSWORD]],
                                validResponseCodes: '200:299',
                                ignoreSslErrors: true
                            )
                            echo "Response Status: ${response.status}"
                            echo "Response Content: ${response.content}"
                            allureAttach('Запрос getPresignedUrl', jsonBody)
                            allureAttach("Ответ getPresignedUrl (${response.status})", response.content)

                            def jsonSlurper = new groovy.json.JsonSlurper()
                            def responseJson = jsonSlurper.parseText(response.content)
                            def uploadUrl = responseJson.uploadUrl
                            env.versionID = responseJson.id

                            echo "Extracted uploadUrl: ${uploadUrl}"
                            env.UPLOAD_URL = uploadUrl
                            echo "Saved uploadUrl to env variable: ${env.UPLOAD_URL}"
                        } catch (Exception e) {
                            echo "Request failed with error: ${e.getMessage()}"
                            error "Failed to get presigned URL: ${e.getMessage()}"
                        }
                    }
                }
            }
        }
        stage("Получение .dt"){
            steps{
                script{
                    allureStep('Получение .dt (загрузка .cf, обновление, выгрузка)') {
                        bat """
                        chcp 65001
                        @call vrunner session kill --db grm --db-user "Админ" --db-pwd "" --v8version "${env.VERSION_PLATFORM}" --uccode grm
                        @call vrunner load --src "${env.foldercf}\\${params.version}.cf" --ibconnection /Slocalhost/grm --v8version "${env.VERSION_PLATFORM}" --uccode grm
                        @call vrunner updatedb --ibconnection /Slocalhost/grm --v8version "${env.VERSION_PLATFORM}" --uccode grm
                        @call vrunner dump dt/1Cv8.dt --ibconnection /Slocalhost/grm --v8version "${env.VERSION_PLATFORM}" --uccode grm
                        @call vrunner session unlock --db grm --db-user "Админ" --db-pwd "" --v8version "${env.VERSION_PLATFORM}" --uccode grm
                        """
                    }
                }
            }
        }
		stage('Загрузка файла в объектное хранилище') {
            steps {
               script {
                    allureStep('Загрузка .dt в объектное хранилище') {
                        try {

                            def uploadUrl = UPLOAD_URL
                            def filePath = "dt/1Cv8.dt" // путь к файлу

                            // Проверка наличия файла
                            if (!fileExists(filePath)) {
                                error "File not found at: ${filePath}"
                            }

                            echo "Uploading file from: ${filePath}"
                            echo "Target URL: ${uploadUrl}"

                            sh """
                                curl --fail \
                                -X PUT \
                                -H "Content-Type: application/octet-stream" \
                                --upload-file "${filePath}" \
                                "${uploadUrl}"
                            """
                            echo "Upload finished successfully"

                        } catch (Exception e) {

                            echo "Upload failed with error: ${e.getMessage()}"
                            error "Failed to upload file: ${e.getMessage()}"

                        }
                    }
                }
            }
        }
		stage('Установка версии по умолчанию') {
			steps {
				script {
					allureStep('Установка версии по умолчанию') {
						try {
							def response = httpRequest(
								url: "https://1capp.link.1c.ru/1capp-ecw-admin/hs/ECWConfPublication/v1/setDefaultVersion?applicationId=${env.applicationId}&versionId=${env.versionID}",
								httpMode: 'POST',
								contentType: 'APPLICATION_JSON',
								customHeaders: [[name: 'Authorization', value: 'Basic ' + PASSWORD]],
								validResponseCodes: '200:299', // Ожидаем успешные коды ответа
								ignoreSslErrors: true // Если нужно игнорировать ошибки SSL
							)
							echo "Response Status: ${response.status}"
							echo "Response Content: ${response.content}"
							allureAttach("Ответ setDefaultVersion (${response.status})", response.content)
						} catch (Exception e) {
							echo "Request failed with error: ${e.getMessage()}"
							error "Failed to set default version: ${e.getMessage()}"
						}
					}
				}
			}
		}
    }
    post {
        always {
            script {
                // Allure-отчет по сборке: успешно или нет, по каким шагам и с какой ошибкой
                try {
                    boolean ok = currentBuild.currentResult == 'SUCCESS'
                    String product = env.folderProduct ?: "${params.nameProduct}"
                    def failedStep = allureSteps.find { it.status == 'failed' }
                    def result = [
                        uuid      : UUID.randomUUID().toString(),
                        historyId : "grm-${params.nameProduct}".toString(),
                        name      : "${product} | ${params.version} — отправка в ГРМ".toString(),
                        fullName  : "GRM.${params.nameProduct}".toString(),
                        status    : ok ? 'passed' : (currentBuild.currentResult == 'ABORTED' ? 'skipped' : 'failed'),
                        stage     : 'finished',
                        start     : currentBuild.startTimeInMillis,
                        stop      : System.currentTimeMillis(),
                        steps     : allureSteps,
                        labels    : [[name: 'suite', value: 'ГРМ'],
                                     [name: 'feature', value: product],
                                     [name: 'story', value: "${params.version}".toString()]],
                        parameters: [[name: 'Продукт', value: "${params.nameProduct}".toString()],
                                     [name: 'Версия', value: "${params.version}".toString()]],
                        links     : [[name: "Сборка Jenkins #${BUILD_NUMBER}".toString(), url: "${env.BUILD_URL}".toString(), type: 'link']]
                    ]
                    if (!ok) {
                        result.statusDetails = [message: failedStep
                            ? "Ошибка на шаге «${failedStep.name}»: ${failedStep.statusDetails?.message}".toString()
                            : "Сборка завершилась со статусом ${currentBuild.currentResult}".toString()]
                    }
                    writeFile file: "allure-results/${result.uuid}-result.json",
                              text: groovy.json.JsonOutput.toJson(result), encoding: 'UTF-8'
                    allure includeProperties: false, jdk: '', results: [[path: 'allure-results']]
                } catch (Exception e) {
                    echo "Allure report was not built: ${e.getMessage()}"
                }
            }
        }
        success {
            script {
                echo messageText()
                def encodedText = URLEncoder.encode(messageText(), 'UTF-8')
                httpRequest(
                    url: "https://api.telegram.org/bot${env.botToken}/sendMessage?chat_id=${env.chatId}&text=${encodedText}",
                    httpMode: 'GET',
                    httpProxy: "${env.proxyUrl}"
                )
			}
        }
        failure {
            script {
                echo messageTextError()
                def encodedText = URLEncoder.encode(messageTextError(), 'UTF-8')
                httpRequest(
                        url: "https://api.telegram.org/bot${env.botToken}/sendMessage?chat_id=${env.chatId}&text=${encodedText}",
                        httpMode: 'GET',
                        httpProxy: "${env.proxyUrl}"
                    )
            }
        }
    }
}

def messageText() {
    return """
✅ ${env.folderProduct} | ${params.version} — Отправлен в ГРМ
Allure-отчет: ${env.BUILD_URL}allure
""".stripIndent().trim()
}
def messageTextError() {
    def failedStep = allureSteps.find { it.status == 'failed' }
    return """
❌ ${env.folderProduct ?: params.nameProduct} | ${params.version} — Ошибка при загрузке в ГРМ!
${failedStep ? "Шаг: ${failedStep.name}" : ''}
Allure-отчет: ${env.BUILD_URL}allure
""".stripIndent().trim()
}
