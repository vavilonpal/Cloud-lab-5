# Лабораторная работа №5. Облачные базы данных. Amazon RDS, DynamoDB
Выполнил: Алексеев Сергей
Группа: IA-2303

## Цель работы
Целью работы является ознакомиться с сервисами Amazon RDS (Relational Database Service) и Amazon DynamoDB, а также научиться:

- Создавать и настраивать экземпляры реляционных баз данных в облаке AWS с использованием Amazon RDS.
- Понимать концепцию Read Replicas и применять их для повышения производительности и отказоустойчивости баз данных.
- Подключаться к базе данных Amazon RDS с виртуальной машины EC2 и выполнять базовые операции с данными (создание, чтение, обновление, удаление записей - CRUD).
- (_Дополнительно_) Ознакомиться с сервисом Amazon DynamoDB и освоить работу с хранением данных в NoSQL-формате.

### Шаг 1. Подготовка среды (VPC/подсети/SG)

1. **Создание VPC**

   * Заходим в **AWS Console → VPC → Create VPC → VPC and more**.
   * Имя VPC: `project-vpc`.
   * Создаём:

     * 2 публичные подсети в разных AZ.
     * 2 приватные подсети в разных AZ.

   > Публичные подсети будут использоваться для EC2, приватные — для RDS.
![alt text](/images/image.png)

2. **Создание группы безопасности для приложения (web-security-group)**


   * Разрешаем входящий трафик:

     * **HTTP (порт 80)**: источник — любой (`0.0.0.0/0`).
     * **SSH (порт 22)**: источник — ваш IP (для учебных целей можно открыть для любого источника).
   ![alt text](/images/image-1.png)
  3. Создайте группу безопасности (`db-mysql-security-group`) для вашей базы данных, разрешающий следующий трафик:
   - Входящий: MySQL/Aurora (порт 3306) от `web-security-group` (т.е. только ресурсы, принадлежащие этой группе безопасности, смогут подключаться к базе данных);
   ![alt text](/images/image-3.png)

4. Измените `web-security-group`, добавив правило для исходящего трафика:
   - Исходящий: MySQL/Aurora (порт 3306) к `db-mysql-security-group` (т.е. ваше приложение сможет инициализировать соединение с базой данных).
   ![alt text](/images/image-4.png)



### Шаг 2. Развертывание Amazon RDS

1. Перейдите в консоль Amazon Aurora and RDS.
2. Создайте `Subnet Group` для вашей базы данных.

   > Что такое Subnet Group? И зачем необходимо создавать Subnet Group для базы данных?
   **Subnet Group** - набор подсетей, где провайдеру разрешено размещать ресурс, в нашем случае это база данных, но также можно кеш, кластер

   - Название: `project-rds-subnet-group`
   - Выберите созданный ранее VPC и добавьте 2 приватные подсети из 2 разных AZ.
![alt text](/images/image-5.png)


3. Создайте экземпляр базы данных Amazon RDS (Databases -> Create database).
4. В разделе `Choose a database creation method` выберите `Standard Create`. Это позволит вам настроить все параметры базы данных вручную, что полезно для учебных целей.
5. Выберите следующие параметры базы данных:
   - Engine type: `MySQL`
   - Version: `MySQL 8.0.42` (или последнюю доступную версию)
   - Templater: `Free tier` (так как это учебная среда)
   - Availability and durability: `Single-AZ DB instance deployment`
   - DB instance identifier (название сервера базы данных): `project-rds-mysql-prod`
   - Master username: `admin` (имя пользователя администратора базы данных)
   - _Master password_ введите и подтвердите пароль для пользователя администратора (обязательно запомните его, он понадобится для подключения к базе данных).
   - DB instance class: `Burstable classes (includes t classes)`, `db.t3.micro` (подходит для учебных целей)
   - Storage:
     - Storage type: `General Purpose SSD (gp3)`
     - Allocated storage: `20 GB` (минимально доступный размер для учебных целей)
     - Enable storage autoscaling: `Checked` (это позволит базе данных автоматически увеличивать размер хранилища при необходимости)
     - Maximum storage threshold: `100 GB`
   - Connectivity (подключение)
     - Выберите `Don’t connect to an EC2 compute resource`
     - Virtual private cloud (VPC) выберите созданный ранее VPC
     - DB subnet group: выберите созданную ранее Subnet Group `project-rds-subnet-group`
     - Public access: `No` (база данных не будет доступна из интернета)
     - Existing VPC security groups: выберите созданную ранее группу безопасности `db-mysql-security-group`
     - Availability zone: `No preference` (AWS выберет зону автоматически)
   - Additional configuration
     - Initial database name: `project_db` (название базы данных, которая будет создана при инициализации)
     - Backup (Enable automated backup) поставьте галочку (_для создания read replica необходимы бэкапы_)
     - Backup (Enable encryption) снимите галочку (_для учебных целей шифрование не требуется_)
     - Maintanance (Enable auto minor version upgrade) снимите галочку (_для учебных целей автоматическое обновление не требуется_)
   - Нажмите `Create database` для создания базы данных.
6. Дождитесь завершения создания базы данных (статус должен измениться на `Available`).
![alt text](/images/image-6.png)
7. Скопируйте `Endpoint` вашей базы данных (он понадобится для подключения).
project-rds-postgres-prod.c10gk4a0c4tn.eu-central-1.rds.amazonaws.com


### Шаг 3. Создание виртуальной машины для подключения к базе данных

Создайте виртуальную машину EC2 в публичной подсети вашего VPC, чтобы использовать её для подключения к базе данных RDS.

Для виртуальной машины, используйте группу безопасности `web-security-group`, созданную ранее.

Рекомендуется при инициализации виртуальной машины установить MySQL клиент, чтобы упростить подключение к базе данных RDS.

```bash
#!/bin/bash
dnf update -y
dnf install -y postgresql15  # Установка PostgreSQL client (psql)

```
### Шаг 4. Подключение к базе данных и выполнение базовых операций

1. Подключитесь к вашей виртуальной машине EC2 по SSH.
2. Подключитесь к базе данных RDS с помощью MySQL клиента:
   ```bash
   psql -h <RDS_ENDPOINT> -U <user_name> -d <db_name>
   ```
   ![alt text](/images/image-7.png)

   гже, `<RDS_ENDPOINT>` - это скопированный ранее endpoint вашей базы данных RDS.
3. Введите пароль администратора базы данных, который вы указали при создании базы данных.
4. После успешного подключения выберите базу данных:
   ```sql
   USE project_db;
   ```
5. Создайте две таблицы. Между таблицами обязательно должна быть связь 1 ко многим (one-to-many).
   - Например: таблица `categories (id, name)` и таблица `todos (id, title, category_id, status)`, где `category_id` - внешний ключ, ссылающийся на `categories.id`.
   ![alt text](/images/image-8.png)
   ![alt text](/images/image-9.png)
6. Вставьте несколько записей в каждую таблицу (минимум по 3 записи в каждую таблицу).
![alt text](/images/image-10.png)
7. Выполните несколько запросов на выборку данных, включая JOIN между таблицами.
![alt text](/images/image-11.png)
### Шаг 5. Создание Read Replica

1. Выберите базу данных RDS в консоли AWS.
2. Нажмите на кнопку `Actions` и выберите `Create read replica`.
3. Укажите следующие параметры для Read Replica:
   - DB instance identifier: `project-rds-mysql-read-replica`
   - Instance class: `db.t3.micro`
   - Storage type: `General Purpose SSD (gp3)`
   - Monitoring
     - Enable Enhanced monitoring: _снимите галочку_ (для учебных целей не требуется)
   - Public access: `No`
   - VPC security groups: выберите ту же группу безопасности `db-mysql-security-group`
4. Дождитесь, пока реплика перейдёт в `Available`. У неё будет свой `endpoint` (_только для чтения_).
5. Подключитесь к Read Replica с вашей виртуальной машины EC2 и выполните запросы на чтение данных (SELECT) из таблиц, созданных на основном экземпляре базы данных.
![alt text](/images/image-12.png)
   > Какие данные вы видите? Объясните почему.
   **Мы увидим** те же данные и струкутры как в основной базе, так как Read Replica - это асинхронная репликация основного инстанса RDS. Но возможно задежрка и реплика может отставать от основного инстанса. Это называется **replication lag**
#### Шаг 6a. Развертывание CRUD приложения

1. _Разработайте и разверните_ простое веб-приложение на вашей виртуальной машине Amazon EC2, которое подключается к базе данных Amazon RDS и выполняет базовые операции с данными (создание, чтение, обновление, удаление записей - CRUD).
2. Настройте приложение таким образом, чтобы для операций записи и изменения данных использовался основной экземпляр (`master instance`), а для операций чтения - реплика для чтения (`read replica`).

3. Настраиваем свойства подключения к дб для чтения и записи
```yaml
    datasource:
    read:
      username: postgres
      password: admin123123
      jdbc-url: jdbc:postgresql://project-rds-postgres-read-replica.c10gk4a0c4tn.eu-central-1.rds.amazonaws.com:5432/project_db
      driver-class-name: org.postgresql.Driver
    write:
      username: postgres
      password: admin123123
      jdbc-url: jdbc:postgresql://project-rds-postgres-prod.c10gk4a0c4tn.eu-central-1.rds.amazonaws.com:5432/project_db
      driver-class-name: org.postgresql.Driver

  # Flyway properties
  flyway:
    enabled: false
  custom-flyway:
    read:
      username: postgres
      password: admin123123
      jdbc-url: jdbc:postgresql://project-rds-postgres-read-replica.c10gk4a0c4tn.eu-central-1.rds.amazonaws.com:5432/project_db
      driver-class-name: org.postgresql.Driver
    write:
      username: postgres
      password: admin123123
      jdbc-url: jdbc:postgresql://project-rds-postgres-prod.c10gk4a0c4tn.eu-central-1.rds.amazonaws.com:5432/project_db
      driver-class-name: org.postgresql.Driver
```

Далее  соибраем jar файл  и загружаем его на инстанс ес2 с помощю команды
```shell
 scp -i "C:/Users/admin/Desktop/student-key-k1.pem" C:/Users/admin/IdeaProjects/spring-laboratory-work/build/libs/app11.jar ec2-user@3.127.81.51:/home/ec2-user/
app11.jar  
```

Запускаем загруженную сборку
```shell
java -jar app11.jar
```
![alt text](/images/image-14.png)

![alt text](/images/image-15.png)

Вывод старта приложения гвоорит нам о то что приложение успеншо работает и подключлось ко всем базама Aurora/PostgreSQL

## Корректность работы
Отправляем запрос со своего компа, но перед этим добавляем правило достпуа в секуриит груп
![alt text](/images/image-16.png)
Послдений лог говорит о том что запрос был отправлен на реплику
![alt text](/images/image-17.png)

![alt text](/images/image-18.png)

![alt text](/images/image-19.png)
