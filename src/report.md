# DO5_SimpleDocker-1

## Part 1. Готовый докер

* Возьми официальный докер-образ с **nginx** и выкачай его при помощи `docker pull`.  
![screen](ScreenShots/1.1.png)

* Проверь наличие докер-образа через `docker images`.  
![screen](ScreenShots/1.2.png)

* Запусти докер-образ через `docker run -d [image_id|repository]`.  
![screen](ScreenShots/1.3.png)

* Проверь, что образ запустился через `docker ps`.  
![screen](ScreenShots/1.4.png)

* Посмотри информацию о контейнере через `docker inspect [container_id|container_name]`. По выводу команды определи и помести в отчёт размер контейнера, список замапленных портов и ip контейнера.  
1. ip контейнера  
![screen](ScreenShots/1.5.png)
2. список замапленных портов  
![screen](ScreenShots/1.6.png)
3. размер контейнера  
![screen](ScreenShots/1.7.png)

* Останови докер образ через `docker stop [container_id|container_name]`.  
![screen](ScreenShots/1.8.png)

* Проверь, что образ остановился через `docker ps`.  
![screen](ScreenShots/1.9.png)

* Запусти докер с портами 80 и 443 в контейнере, замапленными на такие же порты на локальной машине, через команду *run*.  
![screen](ScreenShots/1.10.png)

* Проверь, что в браузере по адресу *localhost:80* доступна стартовая страница **nginx**.  
![screen](ScreenShots/1.11.png)
![screen](ScreenShots/1.12.png)

* Перезапусти докер контейнер через `docker restart [container_id|container_name]`. Проверь любым способом, что контейнер запустился.  
![screen](ScreenShots/1.13.png)

## Part 2. Операции с контейнером

* Прочитай конфигурационный файл *nginx.conf* внутри докер контейнера через команду *exec*.  
![screen](ScreenShots/2.1.png)

* Создай на локальной машине файл *nginx.conf*.  
![screen](ScreenShots/2.2.png)

* Настрой в нем по пути */status* отдачу страницы статуса сервера **nginx**.  
![screen](ScreenShots/2.3.png)

* Скопируй созданный файл *nginx.conf* внутрь докер-образа через команду `docker cp`.  
![screen](ScreenShots/2.4.png)

* Перезапусти **nginx** внутри докер-образа через команду *exec*.  
![screen](ScreenShots/2.5.png)

* Проверь, что по адресу *localhost:80/status* отдается страничка со статусом сервера **nginx**.  
![screen](ScreenShots/2.6.png)

* Экспортируй контейнер в файл *container.tar* через команду *export*.  
![screen](ScreenShots/2.7.png)

* Останови контейнер.  
![screen](ScreenShots/2.8.png)

* Удали образ через `docker rmi [image_id|repository]`, не удаляя перед этим контейнеры.  
![screen](ScreenShots/2.9.png)

* Удали остановленный контейнер.  
![screen](ScreenShots/2.10.png)

* Импортируй контейнер обратно через команду *import*.  
![screen](ScreenShots/2.11.png)

* Запусти импортированный контейнер.  
![screen](ScreenShots/2.12.png)

* Проверь, что по адресу *localhost:80/status* отдается страничка со статусом сервера **nginx**.  
![screen](ScreenShots/2.13.png)

## Part 3. Мини веб-сервер

* Напиши мини-сервер на **C** и **FastCgi**, который будет возвращать простейшую страничку с надписью `Hello World!`.  
![screen](ScreenShots/3.1.png)

* Напиши свой *nginx.conf*, который будет проксировать все запросы с 81 порта на *127.0.0.1:8080*.  
![screen](ScreenShots/3.2.png)

* Запусти написанный мини-сервер через *spawn-fcgi* на порту 8080.  

1. Скачиваем новый докер-образ.  
![screen](ScreenShots/3.3.png)

2. Обновляем пакеты и скачиваем нужное для запуска сервера.  
![screen](ScreenShots/3.4.png)

3. Копируем файлы в контейнер.  
![screen](ScreenShots/3.5.png)

4. Запускаем сервер.  
![screen](ScreenShots/3.6.png)

* Проверь, что в браузере по *localhost:81* отдается написанная тобой страничка.  
![screen](ScreenShots/3.7.png)

## Part 4. Свой докер

* Напиши свой докер-образ.  
![screen](ScreenShots/4.1.png)

1. собирает исходники мини сервера на FastCgi из Части 3;  
![screen](ScreenShots/4.2.png)

2. запускает его на 8080 порту;  
![screen](ScreenShots/4.3.png)

3. копирует внутрь образа написанный *./nginx/nginx.conf*;  
![screen](ScreenShots/4.4.png)

4. запускает **nginx**.  
![screen](ScreenShots/4.5.png)

* Собери написанный докер-образ через `docker build` при этом указав имя и тег.  
![screen](ScreenShots/4.6.png)

* Проверь через `docker images`, что все собралось корректно.  
![screen](ScreenShots/4.7.png)

* Запусти собранный докер-образ с маппингом 81 порта на 80 на локальной машине и маппингом папки *./nginx* внутрь контейнера по адресу, где лежат конфигурационные файлы **nginx**'а.  
![screen](ScreenShots/4.8.png)

* Проверь, что по localhost:80 доступна страничка написанного мини сервера.  
![screen](ScreenShots/4.9.png)

* Допиши в *./nginx/nginx.conf* проксирование странички */status*, по которой надо отдавать статус сервера **nginx**.  
![screen](ScreenShots/4.10.png)

* Перезапусти докер-образ.  
![screen](ScreenShots/4.11.png)

* Проверь, что теперь по *localhost:80/status* отдается страничка со статусом **nginx**.  
![screen](ScreenShots/4.12.png)

## Part 5. **Dockle**

* ##### Просканируй образ из предыдущего задания через `dockle [image_id|repository]`.  
![screen](ScreenShots/5.1.png)
![screen](ScreenShots/5.2.png)

* Исправь образ так, чтобы при проверке через **dockle** не было ошибок и предупреждений.  
![screen](ScreenShots/5.3.png)
![screen](ScreenShots/5.4.png)

## Part 6. Базовый **Docker Compose**

* Напиши файл *docker-compose.yml*, с помощью которого:  
1) Подними докер-контейнер из [Части 5](#part-5-инструмент-dockle) _(он должен работать в локальной сети, т.е. не нужно использовать инструкцию **EXPOSE** и мапить порты на локальную машину)_.  
2) Подними докер-контейнер с **nginx**, который будет проксировать все запросы с 8080 порта на 81 порт первого контейнера.  
Замапь 8080 порт второго контейнера на 80 порт локальной машины.  

Останови все запущенные контейнеры.  
Собери и запусти проект с помощью команд `docker-compose build` и `docker-compose up`.
Проверь, что в браузере по *localhost:80* отдается написанная тобой страничка, как и ранее.  
![screen](ScreenShots/6.1.png)