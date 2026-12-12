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
<img width="1916" height="691" alt="image" src="https://github.com/user-attachments/assets/f0e1368d-f6bd-4ac3-9f96-b5992a7f3e34" />

Перейдите в меню просмотра логов в kibana (Discover) и самостоятельно изучите, как отображаются логи и как производить поиск по логам. \
<img width="1918" height="799" alt="image" src="https://github.com/user-attachments/assets/d8598459-0d96-4fa7-b635-a52dcd8dd94d" />

Настройка периода времени \
<img width="421" height="213" alt="image" src="https://github.com/user-attachments/assets/3f475cdf-f4e4-4a83-a470-09cd7eecffd0" />

Поиск логов \
<img width="1876" height="655" alt="image" src="https://github.com/user-attachments/assets/c63518b3-61a2-46ed-8499-07e028acdf4b" />
<img width="1732" height="665" alt="image" src="https://github.com/user-attachments/assets/9a88d7bf-5767-4539-9712-7f699b3d438d" />

В манифесте директории help также приведенно dummy-приложение, которое генерирует рандомные события в stdout-контейнера. Эти логи должны порождать индекс logstash-* в elasticsearch. Если этого индекса нет — воспользуйтесь советами и источниками из раздела «Дополнительные ссылки» этого задания. \
<img width="512" height="174" alt="image" src="https://github.com/user-attachments/assets/31efd7fc-6c35-4adb-96ae-fbb2a90cc98c" />

Создал фильтр и применил \
<img width="962" height="373" alt="image" src="https://github.com/user-attachments/assets/a8466fe9-3e6f-4adf-bab3-0c3fc80d547f" />
<img width="937" height="819" alt="image" src="https://github.com/user-attachments/assets/af534882-9cf5-48a2-8bd5-29bf02a608b9" />

Перезапустил контейнер 
```
docker restart some_app && docker logs -f --tail 10 some_app
```
<img width="660" height="319" alt="image" src="https://github.com/user-attachments/assets/e0f0dfec-236b-4ece-89d7-9f2d7e61ca20" />
<img width="712" height="656" alt="image" src="https://github.com/user-attachments/assets/cbf564af-4ddd-4ddd-8587-0679009062be" />




