## Подготовка к выполнению
<img width="1551" height="312" alt="image" src="https://github.com/user-attachments/assets/5b733052-aaa7-4659-8b16-9cefdc4a44a4" />

<img width="929" height="648" alt="image" src="https://github.com/user-attachments/assets/99f0dc4e-bf44-449e-a12a-e07460bd91b8" />


## Задание 1
Создайте новый проект в teamcity на основе fork.

### Выполнение
<img width="727" height="495" alt="image" src="https://github.com/user-attachments/assets/7cbd23cf-8fa1-477f-8c81-8ac14ab4dbf9" />
<img width="1632" height="423" alt="image" src="https://github.com/user-attachments/assets/ca2b215d-78e7-45a3-9cf8-137e67f6348e" />

## Задание 2
Сделайте autodetect конфигурации.

### Выполнение
<img width="1511" height="401" alt="image" src="https://github.com/user-attachments/assets/2733b3ee-82c1-4efe-900f-385a9f02d081" />

## Задание 3
Сохраните необходимые шаги, запустите первую сборку master.

### Выполнение
<img width="1506" height="508" alt="image" src="https://github.com/user-attachments/assets/d34a1295-b414-438e-8559-fb91134c39e3" />

## Задание 4
Поменяйте условия сборки: если сборка по ветке master, то должен происходит mvn clean deploy, иначе mvn clean test.

### Выполнение
<img width="1149" height="718" alt="image" src="https://github.com/user-attachments/assets/2fe8acfc-0de6-4981-bb0e-05f2e8c1a2ee" />

## Задание 5
Для deploy будет необходимо загрузить settings.xml в набор конфигураций maven у teamcity, предварительно записав туда креды для подключения к nexus.

### Выполнение
<img width="1373" height="507" alt="image" src="https://github.com/user-attachments/assets/1939890a-c26f-49aa-96ab-1010c02d6e4d" />

## Задание 6
В pom.xml необходимо поменять ссылки на репозиторий и nexus.

### Выполнение
<img width="1056" height="377" alt="image" src="https://github.com/user-attachments/assets/3e98219f-3cf5-496a-93d8-a6b53d7d3be7" />

## Задание 7
Запустите сборку по master, убедитесь, что всё прошло успешно и артефакт появился в nexus.

### Выполнение
<img width="1503" height="430" alt="image" src="https://github.com/user-attachments/assets/83316452-6186-422a-b696-32d55ebd7658" />
<img width="800" height="538" alt="image" src="https://github.com/user-attachments/assets/e2e974b2-cddc-4d9f-9302-822497c44e0f" />

## Задание 8
Мигрируйте build configuration в репозиторий.

### Выполнение
<img width="328" height="377" alt="image" src="https://github.com/user-attachments/assets/79d9796b-065b-4c5c-b225-2ddddcd09145" />
<img width="793" height="461" alt="image" src="https://github.com/user-attachments/assets/ab98a856-721e-4bc0-a9e7-f7f99ebf4df4" />

## Задание 9
Создайте отдельную ветку feature/add_reply в репозитории.

### Выполнение
<img width="930" height="218" alt="image" src="https://github.com/user-attachments/assets/e85755eb-fe3f-4626-bf29-2df8744fbd58" />

## Задание 10
Напишите новый метод для класса Welcomer: метод должен возвращать произвольную реплику, содержащую слово hunter.

### Выполнение
<img width="792" height="318" alt="image" src="https://github.com/user-attachments/assets/93145c84-c10f-4b6f-895c-52cf344be0d5" />

## Задание 11
Дополните тест для нового метода на поиск слова hunter в новой реплике.

### Выполнение
<img width="783" height="294" alt="image" src="https://github.com/user-attachments/assets/ad6ebad0-48ed-4c5d-99e9-96d476fc0f55" />
<img width="600" height="271" alt="image" src="https://github.com/user-attachments/assets/7c0a57f1-1f76-4bce-9728-8fa949134c0e" />


## Задание 12
Сделайте push всех изменений в новую ветку репозитория.

### Выполнение
Готово

## Задание 13
Убедитесь, что сборка самостоятельно запустилась, тесты прошли успешно.

### Выполнение
<img width="1001" height="363" alt="image" src="https://github.com/user-attachments/assets/4d741760-7d09-44e2-afc5-e5bf63d944cf" />
<img width="884" height="449" alt="image" src="https://github.com/user-attachments/assets/b535c8bc-2e98-414a-9d15-6c8ecf7a75a1" />

## Задание 14
Внесите изменения из произвольной ветки feature/add_reply в master через Merge.

### Выполнение
<img width="933" height="727" alt="image" src="https://github.com/user-attachments/assets/b7143116-e194-4401-b71a-8880aab81c87" />

## Задание 15
Убедитесь, что нет собранного артефакта в сборке по ветке master.

### Выполнение
Ошибка возникает из-за того, что репозиторий maven-releases в Nexus запрещает перезапись уже существующих версий артефактов (status code: 400, reason phrase: Repository does not allow updating assets: maven-releases).
```
 Failed to execute goal org.apache.maven.plugins:maven-deploy-plugin:3.1.2:deploy (default-deploy) on project plaindoll: Failed to deploy artifacts: Could not transfer artifact org.netology:plaindoll:pom:0.0.2 from/to nexus (http://51.250.43.29:8081/repository/maven-releases): status code: 400, reason phrase: Repository does not allow updating assets: maven-releases (400)
```

## Задание 16
Настройте конфигурацию так, чтобы она собирала .jar в артефакты сборки.

### Выполнение
<img width="863" height="608" alt="image" src="https://github.com/user-attachments/assets/af9e1125-e5bb-4b4a-93c8-df25029d8e02" />
<img width="735" height="751" alt="image" src="https://github.com/user-attachments/assets/2b0430f6-5254-47f0-bb39-aa464589ec66" />

## Задание 17
Проведите повторную сборку мастера, убедитесь, что сбора прошла успешно и артефакты собраны.

### Выполнение
<img width="1503" height="489" alt="image" src="https://github.com/user-attachments/assets/951d4a48-549a-467c-ab37-212420c3c132" />
<img width="1193" height="531" alt="image" src="https://github.com/user-attachments/assets/7c3fe6e3-e882-44bc-be61-9622a651986b" />

## Задание 18
Проверьте, что конфигурация в репозитории содержит все настройки конфигурации из teamcity.

### Выполнение
<img width="1064" height="258" alt="image" src="https://github.com/user-attachments/assets/e7d4a996-8a14-4e7e-9102-dff4010ed05e" />
<img width="1173" height="469" alt="image" src="https://github.com/user-attachments/assets/c9923077-0d00-4544-bedf-9532ab3d00f7" />

## Задание 19
В ответе пришлите ссылку на репозиторий.

### Выполнение
[github](https://github.com/Legend1Demp8/example-teamcity/tree/master)







