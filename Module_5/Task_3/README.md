## Задание 1
Результатом выполнения задания должны быть:
1) Скриншот docker ps через 5 минут после старта всех контейнеров (их должно быть 5);
<img width="1484" height="129" alt="image" src="https://github.com/user-attachments/assets/23f38388-4704-425f-9fd2-1cb6c27c4368" />

2) Скриншот интерфейса kibana;
<img width="1003" height="773" alt="image" src="https://github.com/user-attachments/assets/63a48b8d-b5e9-4257-bd42-2417fade438c" />
<img width="1832" height="522" alt="image" src="https://github.com/user-attachments/assets/76bfcf10-3446-481d-9bb3-b3aa8422002d" />

3) docker-compose манифест (если вы не использовали директорию help);
4) Ваши yml-конфигурации для стека (если вы не использовали директорию help).

## Задание 2
Перейдите в меню создания index-patterns в kibana и создайте несколько index-patterns из имеющихся.
<img width="1736" height="852" alt="image" src="https://github.com/user-attachments/assets/465bed94-97c7-4836-a76b-413e43141609" />

Перейдите в меню просмотра логов в kibana (Discover) и самостоятельно изучите, как отображаются логи и как производить поиск по логам.

В манифесте директории help также приведенно dummy-приложение, которое генерирует рандомные события в stdout-контейнера. Эти логи должны порождать индекс logstash-* в elasticsearch. Если этого индекса нет — воспользуйтесь советами и источниками из раздела «Дополнительные ссылки» этого задания.
