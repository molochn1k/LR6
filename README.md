# LR6
Лабораторная работа №6

# Система контроля версий

## Цель работы
Изучение базовых возможностей системы управления версиями, опыт работы с Git Api, опыт работы с локальным и удаленным репозиторием.

## 1. Клон репозитория и добавление файла через интерфейс GitHub

Изначально был выполнен клон репозитория в локальное хранилище с помощью команды git clone. ![Клонирование репозитория](screenshots/1.png)

В интерфейсе GitHub с помощью add был добавлен файл fileFromGitHubInterface, и сделан pull для получения данного файла в личный репозиторий. ![Подтягивание изменений в локальный репозиторий командой Pull](screenshots/2.png)

## 2. Настройка клиента Git

Далее были добавлены имя пользователя и email. Эти данные будут использоваться при создании коммитов. ![Настройка имени и email](screenshots/3.png)

## 3. Получение истории операций для каждой из веток и последующее их слияние.

Для начала необходимо создать новую ветку с помощью команды git branch "название ветки", далее переходим в эту ветку командой checkout, изменяем файл mergefile.txt и коммитим изменения. Далее меняем тот же файл в ветке master и разрешаем merge conflict в файле и после этого удаляем новую ветку feature.
![изменяем файл в ветке feature](screenshots/4.png)
![изменяем файл в ветке master](screenshots/5.png)
![просмотр истории операций](screenshots/6.png)
![просмотр истории операций](screenshots/7.png)
![слияние](screenshots/8.png)
![удаление ветки](screenshots/9.png)

## 4. Добавление изменений и откат коммита

Во-первых, создаем файл firstFile.txt и коммитим его, после добавляем еще один файл secondFile.txt и так же его коммитим. После второго коммита делаем откат с помощью команды git reset
![Добавление файлов и откат коммита](screenshots/10.png)

## 5. Лог команд
```bash
git clone https://github.com/molochn1k/LR6.git
cd LR6
git pull
ls
git config user.name "4414 Иосифян С.А"
git config user.email "sergey.koffi.96@mail.ru"
git branch feature
git checkout feature
git status
git add .
git commit -m "change mergefile.txt from feature"
git checkout master
git status
git add .
git commit -m "change mergefile.txt from master"
git checkout feature
git log --oneline
git checkout master
git log --oneline
git merge feature
git status
git add .
git commit
git branch -d feature
git status
git add .
git commit -m "add firstFile.txt"
git status
git add .
git commit -m "add secondFile.txt"
git status
git reset --hard HEAD~1
```

##  6 История операций

```bash
2969ffa | 2025-11-15 | 4414 Иосифян С.А | add firstFile.txt
ab364bf | 2025-11-15 | 4414 Иосифян С.А | Merge branch 'feature'
3d72d6d | 2025-11-15 | 4414 Иосифян С.А | change mergefile.txt from master
45a23d8 | 2025-11-15 | 4414 Иосифян С.А | change mergefile.txt from feature
06e3832 | 2025-11-15 | molochn1k | Create fileFromGH
921f53b | 2020-11-21 | Kurtyanik | Обновление информации
c08a654 | 2020-11-21 | Kurtyanik | Файл создан пустым
3c6e913 | 2020-11-21 | Kurtyanik | Initial commit

```

## 7 Выводы
В данной работе были изучены базовые команды для работы с личным и удалённым репозиторием в системе управления версиями. Работа проводилась в среде Git Bash, были использованы команды git pull, git clone, git add, git commit, git checkout, git merge и др.
