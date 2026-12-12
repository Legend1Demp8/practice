## Задание 1
### Используя директорию help внутри этого домашнего задания, запустите связку prometheus-grafana.
<img width="1601" height="172" alt="image" src="https://github.com/user-attachments/assets/360866c2-1cdc-4618-8686-3f1ebf3e2b3c" />

### Зайдите в веб-интерфейс grafana, используя авторизационные данные, указанные в манифесте docker-compose.
<img width="1053" height="562" alt="image" src="https://github.com/user-attachments/assets/fee102cf-91e6-451c-8639-f2305939e49f" />

### Подключите поднятый вами prometheus, как источник данных.
<img width="623" height="236" alt="image" src="https://github.com/user-attachments/assets/37b88dc0-914a-4839-b46f-19e5a4c10c7b" />

### Решение домашнего задания — скриншот веб-интерфейса grafana со списком подключенных Datasource.
<img width="944" height="336" alt="image" src="https://github.com/user-attachments/assets/c6fe9cca-b569-4958-aa9d-4a7892016fc4" />

## Задание 2
### Создайте Dashboard и в ней создайте Panels:
утилизация CPU для nodeexporter (в процентах, 100-idle);
```
100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
```
CPULA 1/5/15;
```
node_load1
node_load5
node_load15
```
количество свободной оперативной памяти;
```
node_memory_MemAvailable_bytes
```
количество места на файловой системе.
```
node_filesystem_avail_bytes{fstype!~"tmpfs|devtmpfs|fuse.lxcfs|squashfs|vfat|overlay"}
```
### Для решения этого задания приведите promql-запросы для выдачи этих метрик, а также скриншот получившейся Dashboard.
<img width="1836" height="825" alt="image" src="https://github.com/user-attachments/assets/248b35d6-929e-4d4e-aff2-a8a5acf3b4f3" />

## Задание 3
### Подготовка 
<img width="654" height="833" alt="image" src="https://github.com/user-attachments/assets/942cb0c1-8d52-4379-98c1-93c6f6af4e4d" />
<img width="632" height="450" alt="image" src="https://github.com/user-attachments/assets/8f75cfa0-9057-4b90-9a3c-129f00c57e0d" />

### Создайте для каждой Dashboard подходящее правило alert — можно обратиться к первой лекции в блоке «Мониторинг».
<img width="1500" height="736" alt="image" src="https://github.com/user-attachments/assets/262f46ee-d375-4b7b-9a9a-a55eabf1e0e0" />

### В качестве решения задания приведите скриншот вашей итоговой Dashboard.

### Запустил нагрузку
```
yes > /dev/null &
```
<img width="921" height="357" alt="image" src="https://github.com/user-attachments/assets/dc59ad14-be77-4d95-bfc1-2e78b4500b5e" />

### Сработал алерт
<img width="914" height="347" alt="image" src="https://github.com/user-attachments/assets/491d0e38-6653-41ba-ac2d-85ea60a38119" />
<img width="772" height="376" alt="image" src="https://github.com/user-attachments/assets/a2a40afd-c574-431e-b5ef-c10695958d0b" />

### Финальный dashboard
<img width="1835" height="729" alt="image" src="https://github.com/user-attachments/assets/f2139137-6b98-4159-9516-23de7586868d" />

## Задание 4
### Сохраните ваш Dashboard.Для этого перейдите в настройки Dashboard, выберите в боковом меню «JSON MODEL». Далее скопируйте отображаемое json-содержимое в отдельный файл и сохраните его.
### В качестве решения задания приведите листинг этого файла.
[JSON](https://github.com/Legend1Demp8/practice/blob/main/Module_5/Task_2/dashboard.json)


