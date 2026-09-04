<html>
<body>
<!--StartFragment--><h1 data-pm-slice="1 3 []"><span>Практическое занятие №1</span></h1>
Параметр | Значение
-- | --
Дисциплина | Инструменты девопс
Институт | ИПТИП
Кафедра | Индустриального программирования
Вид учебного материала | Методические указания к практическим занятиям
Преподаватель | Гиматдинов Дамир Маратович
Семестр | 5 семестр, 2026/2027 уч. год

<h4><span>📖 Материалы для самостоятельного изучения</span></h4><ul data-spread="false"><li><p><span>📌 </span><a href="https://habr.com/ru/articles/508590/"><span>Происхождение DevOps: что кроется в названии? (Хабр)</span></a></p></li><li><p><span>📌 </span><a href="https://habr.com/ru/posts/1056680/"><span>DevOps-философия и модель CALMS (Хабр)</span></a></p></li><li><p><span>📌 </span><a href="https://smartreading.ru/summary-by-alias/proekt-feniks-roman-o-tom-kak-devops-menyaet-biznes-k-luchshemu"><span>Краткое содержание книги «Проект Феникс» (Джин Ким)</span></a><span> — настольная книга любого DevOps-инженера</span></p></li></ul><h3><span>3. Метрики DORA</span></h3><p><span>Успешность DevOps-команд измеряют по 4 ключевым метрикам (исследование DORA):</span></p><ol data-spread="false" start="1"><li><p><strong><span>Deployment Frequency</span></strong><span> — частота выкладок на продакшен.</span></p></li><li><p><strong><span>Lead Time for Changes</span></strong><span> — время от коммита до попадания в продакшен.</span></p></li><li><p><strong><span>Change Failure Rate</span></strong><span> — процент неудачных релизов (требующих хотфиксов или откатов).</span></p></li><li><p><strong><span>Time to Restore Service</span></strong><span> — время восстановления после инцидента.</span></p></li></ol><h3><span>4. DevOps на рынке труда</span></h3><p><span>DevOps-инженер — одна из самых востребованных и высокооплачиваемых IT-профессий.</span></p><p><strong><span>Базовый стек Junior DevOps:</span></strong></p><ul data-spread="false"><li><p><span>Linux (Bash, systemd, основы сетей)</span></p></li><li><p><span>Git и стратегии ветвления</span></p></li><li><p><span>Docker (контейнеризация)</span></p></li><li><p><span>CI/CD (GitHub Actions, GitLab CI)</span></p></li><li><p><span>Основы облаков (Yandex Cloud, Selectel и др.)</span></p></li><li><p><span>IaC (Ansible, Terraform)</span></p></li></ul><h4><span>📖 Аналитика и рынок</span></h4><ul data-spread="false"><li><p><span>📌 </span><a href="https://habr.com/ru/articles/1002006/"><span>Как стать DevOps-инженером: зарплаты и грейд (Хабр Карьера)</span></a></p></li><li><p><span>📌 </span><a href="https://hh.ru/search/vacancy?text=Junior+DevOps"><span>Актуальные вакансии Junior DevOps (HH.ru)</span></a></p></li></ul><h2><span>💻 Практическая часть</span></h2><h3><span>Задание 1. Установка и настройка Git</span></h3><h4><span>Шаг 1.1</span></h4><p><span>Убедитесь, что Git установлен. Откройте терминал (в Windows — Git Bash) и выполните:</span></p><pre dir="ltr"><code dir="ltr"><span>git --version</span></code></pre><blockquote><p><span>⚠️ Если Git не установлен, скачайте его с официального сайта: </span><a href="https://git-scm.com/downloads"><span>git-scm.com/downloads</span></a></p></blockquote><h4><span>Шаг 1.2</span></h4><p><span>Настройте свой профиль. Эти данные будут «пришиты» к каждому вашему коммиту и видны всем в истории:</span></p><pre dir="ltr"><code dir="ltr"><span>git config --global user.name "Иван Иванов"
git config --global user.email "ivanov@university.edu"</span></code></pre><h4><span>Шаг 1.3</span></h4><p><span>Проверьте, что настройки сохранились:</span></p><pre dir="ltr"><code dir="ltr"><span>git config --list</span></code></pre><h4><span>Шаг 1.4</span></h4><p><strong><span>(Рекомендуется)</span></strong><span> Установите VS Code как редактор по умолчанию для сообщений коммитов:</span></p><pre dir="ltr"><code dir="ltr"><span>git config --global core.editor "code --wait"</span></code></pre><p><span>📖 </span><strong><span>Документация:</span></strong><span> </span><a href="https://git-scm.com/book/ru/v2/%D0%92%D0%B2%D0%B5%D0%B4%D0%B5%D0%BD%D0%B8%D0%B5-%D0%9F%D0%B5%D1%80%D0%B2%D0%BE%D0%BD%D0%B0%D1%87%D0%B0%D0%BB%D1%8C%D0%BD%D0%B0%D1%8F-%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0-Git"><span>Pro Git Book — Первоначальная настройка (на русском)</span></a></p><h3><span>Задание 2. Регистрация на GitHub и настройка SSH</span></h3><p><span>Работать через HTTPS (по логину и паролю/токену) менее удобно для постоянной работы. Настроим безопасную SSH-аутентификацию.</span></p><h4><span>Шаг 2.1</span></h4><p><span>Зарегистрируйтесь на </span><a href="https://github.com/"><span>github.com</span></a><span> (если ещё нет аккаунта) или на gitverse. Придумайте профессиональный никнейм (без лишних цифр и никнеймов из игр).</span></p><h4><span>Шаг 2.2</span></h4><p><span>Сгенерируйте SSH-ключ (алгоритм </span><code dir="ltr"><span>ed25519</span></code><span> — современный и безопасный):</span></p><pre dir="ltr"><code dir="ltr"><span>ssh-keygen -t ed25519 -C "ваш_email@university.edu"</span></code></pre><p><span>На все вопросы нажимайте </span><strong><span>Enter</span></strong><span> (используйте путь по умолчанию, парольную фразу для ключа можно оставить пустой для упрощения учебной работы).</span></p><h4><span>Шаг 2.3</span></h4><p><span>Скопируйте публичный ключ в буфер обмена:</span></p><pre dir="ltr"><code dir="ltr"><span># Linux / macOS
cat ~/.ssh/id_ed25519.pub | xclip -selection clipboard
# или просто откройте файл ~/.ssh/id_ed25519.pub и скопируйте текст вручную

# Windows (Git Bash)
cat ~/.ssh/id_ed25519.pub</span></code></pre><h4><span>Шаг 2.4</span></h4><p><span>Добавьте ключ в GitHub:</span></p><ol data-spread="false" start="1"><li><p><span>Откройте </span><strong><span>Settings</span></strong><span> (справа сверху) → </span><strong><span>SSH and GPG keys</span></strong><span> (в левом меню) → </span><strong><span>New SSH key</span></strong><span>.</span></p></li><li><p><span>Вставьте скопированный ключ в поле </span><strong><span>Key</span></strong><span>, дайте ему понятное название (например, </span><code dir="ltr"><span>University Laptop</span></code><span>).</span></p></li></ol><h4><span>Шаг 2.5</span></h4><p><span>Проверьте подключение:</span></p><pre dir="ltr"><code dir="ltr"><span>ssh -T git@github.com</span></code></pre><p><span>Ожидаемый ответ:</span></p><pre dir="ltr"><code dir="ltr"><span>Hi username! You've successfully authenticated, but GitHub does not provide shell access.</span></code></pre><p><span>📖 </span><strong><span>Документация:</span></strong><span> </span><a href="https://docs.github.com/ru/authentication/connecting-to-github-with-ssh"><span>GitHub Docs — Подключение к GitHub по SSH (на русском)</span></a></p><h3><span>Задание 3. Первый репозиторий</span></h3><h4><span>Шаг 3.1</span></h4><p><span>На GitHub создайте новый публичный репозиторий:</span></p><ul data-spread="false"><li><p><span>Название: </span><code dir="ltr"><span>devops-course-2026</span></code></p></li><li><p><span>Поставьте галочку </span><strong><span>Add a README file</span></strong></p></li><li><p><span>Нажмите </span><strong><span>Create repository</span></strong></p></li></ul><h4><span>Шаг 3.2</span></h4><p><span>Клонируйте репозиторий на локальную машину (используйте SSH-адрес, который выдает GitHub):</span></p><pre dir="ltr"><code dir="ltr"><span>git clone git@github.com:ваш_username/devops-course-2026.git
cd devops-course-2026</span></code></pre><h4><span>Шаг 3.3</span></h4><p><span>Создайте файл </span><code dir="ltr"><span>about_me.md</span></code><span> (можно через терминал </span><code dir="ltr"><span>touch about_me.md</span></code><span> или в редакторе кода) и заполните его:</span></p><pre dir="ltr"><code dir="ltr"><span># Обо мне

- ФИО: Иванов Иван
- Группа: ЭФБО
- Технологии, которые хочу освоить в этом курсе:
  1. Docker
  2. CI/CD (GitHub Actions)
  3. Linux (Bash)</span></code></pre><h4><span>Шаг 3.4</span></h4><p><span>Посмотрите статус репозитория:</span></p><pre dir="ltr"><code dir="ltr"><span>git status</span></code></pre><p><span>Обратите внимание: файл подсвечен красным — он пока не отслеживается Git (</span><strong><span>Untracked</span></strong><span>).</span></p><h4><span>Шаг 3.5</span></h4><p><span>Добавьте файл в индекс (staging area) и создайте коммит:</span></p><pre dir="ltr"><code dir="ltr"><span>git add about_me.md
git commit -m "Add about_me.md with student info"</span></code></pre><h4><span>Шаг 3.6</span></h4><p><span>Отправьте изменения на удалённый сервер (GitHub):</span></p><pre dir="ltr"><code dir="ltr"><span>git push origin main</span></code></pre><h4><span>Шаг 3.7</span></h4><p><span>Обновите страницу репозитория на GitHub и убедитесь, что файл там появился.</span></p><p><span>📖 </span><strong><span>Документация:</span></strong><span> </span><a href="https://git-scm.com/book/ru/v2/%D0%9E%D1%81%D0%BD%D0%BE%D0%B2%D1%8B-Git"><span>Pro Git Book — Основы Git (на русском)</span></a></p><h2><span>🏠 Подготовка к следующему занятию</span></h2><ol data-spread="true" start="1"><li><p><strong><span>Теория:</span></strong><span> Прочитайте статью </span><a href="https://habr.com/ru/companies/lad_/articles/868212/"><span>Стандарты групповой разработки в GitFlow-команде (Хабр)</span></a><span>.</span></p><p><span>Подготовьте устный ответ на вопрос: </span><strong><span>«Почему в реальной командной разработке нельзя просто писать всё в ветку </span></strong><code dir="ltr"><strong><span>main</span></strong></code><strong><span>?»</span></strong></p></li><li><p><strong><span>Практика:</span></strong></p><ul data-spread="false"><li><p><span>Создайте в вашем репозитории файл </span><code dir="ltr"><span>goals.md</span></code><span> и опишите 3 конкретные цели, которые вы ставите перед собой на этот семестр.</span></p></li><li><p><span>Сделайте коммит и запушьте изменения.</span></p></li><li><p><span>Установите VS Code (если ещё не установлен), откройте в нём папку репозитория и изучите встроенную панель </span><strong><span>Source Control</span></strong><span> (значок ветки слева).</span></p></li></ul></li></ol><h2><span>❓ Контрольные вопросы (для самопроверки)</span></h2><ol data-spread="false" start="1"><li><p><span>Какую главную проблему решает культура DevOps?</span></p></li><li><p><span>Расшифруйте аббревиатуру CALMS и назовите её компоненты.</span></p></li><li><p><span>В чём разница между </span><code dir="ltr"><span>git add</span></code><span> и </span><code dir="ltr"><span>git commit</span></code><span>?</span></p></li><li><p><span>Зачем нужен SSH-ключ и почему он безопаснее/удобнее постоянного ввода пароля?</span></p></li><li><p><span>Что означают слова </span><code dir="ltr"><span>origin</span></code><span> и </span><code dir="ltr"><span>main</span></code><span> в команде </span><code dir="ltr"><span>git push origin main</span></code><span>?</span></p></li><li><p><span>Назовите любые две из четырёх метрик DORA.</span></p></li></ol><!--EndFragment-->
</body>
</html>Практическое занятие №1

Параметр

Значение

Дисциплина

Инструменты девопс

Институт

ИПТИП

Кафедра

Индустриального программирования

Вид учебного материала

Методические указания к практическим занятиям

Преподаватель

Гиматдинов Дамир Маратович

Семестр

5 семестр, 2026/2027 уч. год

Ссылка на материал:
https://gitverse.ru/dgimatdinov/DevOps_2026/content/master/DEV_1.md

Тема: Введение в DevOps. Установка и первичная настройка Git и GitHub
Дисциплина: DevOps-практикум
Курс: 3
Занятие: 1 из 16
Блок: Git и GitHub (занятие 1 из 4)
Форма работы: Индивидуальная

🎯 Цель работы

Сформировать представление о DevOps как о культуре, методологии и наборе инженерных практик.

Познакомиться с историей возникновения DevOps и текущей ситуацией на рынке труда.

Установить и настроить Git, зарегистрироваться на GitHub, настроить SSH-аутентификацию.

Создать первый репозиторий и выполнить базовые операции: add, commit, push.

📚 Теоретическая справка

1. Что такое DevOps?

DevOps (от англ. Development и Operations) — это культура и набор практик, направленных на автоматизацию и унификацию процессов между командами разработки (Dev) и эксплуатации (Ops).

Главная цель — выпускать качественный продукт быстрее, чаще и надёжнее.

Ключевая проблема, которую решает DevOps — «Стена недопонимания» (Wall of Confusion):

Разработчики хотят быстро вносить изменения, выпускать новые фичи.

Системные администраторы хотят стабильности и предсказуемости, чтобы система не падала.

Итог: релизы редкие, болезненные, а фраза «на моей машине работает» становится мемом.

DevOps ломает эту стену через автоматизацию, общую ответственность и единые инструменты.

2. Краткая история

Период

Этап

Особенность

до 2000

Waterfall

Релиз раз в год, долгие циклы согласований

2001

Agile-манифест

Спринты, короткие итерации разработки

2009

DevOpsDays

Патрик Дебуа вводит термин DevOps

2013

Docker

Контейнеризация меняет правила игры

2015+

Kubernetes, IaC

Эра облаков и Infrastructure as Code

📖 Материалы для самостоятельного изучения

📌 [Происхождение DevOps: что кроется в названии? (Хабр)](https://habr.com/ru/articles/508590/)

📌 [DevOps-философия и модель CALMS (Хабр)](https://habr.com/ru/posts/1056680/)

📌 [Краткое содержание книги «Проект Феникс» (Джин Ким)](https://smartreading.ru/summary-by-alias/proekt-feniks-roman-o-tom-kak-devops-menyaet-biznes-k-luchshemu) — настольная книга любого DevOps-инженера

3. Метрики DORA

Успешность DevOps-команд измеряют по 4 ключевым метрикам (исследование DORA):

Deployment Frequency — частота выкладок на продакшен.

Lead Time for Changes — время от коммита до попадания в продакшен.

Change Failure Rate — процент неудачных релизов (требующих хотфиксов или откатов).

Time to Restore Service — время восстановления после инцидента.

4. DevOps на рынке труда

DevOps-инженер — одна из самых востребованных и высокооплачиваемых IT-профессий.

Базовый стек Junior DevOps:

Linux (Bash, systemd, основы сетей)

Git и стратегии ветвления

Docker (контейнеризация)

CI/CD (GitHub Actions, GitLab CI)

Основы облаков (Yandex Cloud, Selectel и др.)

IaC (Ansible, Terraform)

📖 Аналитика и рынок

📌 [Как стать DevOps-инженером: зарплаты и грейд (Хабр Карьера)](https://habr.com/ru/articles/1002006/)

📌 [Актуальные вакансии Junior DevOps (HH.ru)](https://hh.ru/search/vacancy?text=Junior+DevOps)

💻 Практическая часть

Задание 1. Установка и настройка Git

Шаг 1.1

Убедитесь, что Git установлен. Откройте терминал (в Windows — Git Bash) и выполните:

git --version

⚠️ Если Git не установлен, скачайте его с официального сайта: [git-scm.com/downloads](https://git-scm.com/downloads)

Шаг 1.2

Настройте свой профиль. Эти данные будут «пришиты» к каждому вашему коммиту и видны всем в истории:

git config --global user.name "Иван Иванов"
git config --global user.email "ivanov@university.edu"

Шаг 1.3

Проверьте, что настройки сохранились:

git config --list

Шаг 1.4

(Рекомендуется) Установите VS Code как редактор по умолчанию для сообщений коммитов:

git config --global core.editor "code --wait"

📖 Документация: [Pro Git Book — Первоначальная настройка (на русском)](https://git-scm.com/book/ru/v2/%D0%92%D0%B2%D0%B5%D0%B4%D0%B5%D0%BD%D0%B8%D0%B5-%D0%9F%D0%B5%D1%80%D0%B2%D0%BE%D0%BD%D0%B0%D1%87%D0%B0%D0%BB%D1%8C%D0%BD%D0%B0%D1%8F-%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0-Git)

Задание 2. Регистрация на GitHub и настройка SSH

Работать через HTTPS (по логину и паролю/токену) менее удобно для постоянной работы. Настроим безопасную SSH-аутентификацию.

Шаг 2.1

Зарегистрируйтесь на [github.com](https://github.com/) (если ещё нет аккаунта) или на gitverse. Придумайте профессиональный никнейм (без лишних цифр и никнеймов из игр).

Шаг 2.2

Сгенерируйте SSH-ключ (алгоритм ed25519 — современный и безопасный):

ssh-keygen -t ed25519 -C "ваш_email@university.edu"

На все вопросы нажимайте Enter (используйте путь по умолчанию, парольную фразу для ключа можно оставить пустой для упрощения учебной работы).

Шаг 2.3

Скопируйте публичный ключ в буфер обмена:

# Linux / macOS
cat ~/.ssh/id_ed25519.pub | xclip -selection clipboard
# или просто откройте файл ~/.ssh/id_ed25519.pub и скопируйте текст вручную

# Windows (Git Bash)
cat ~/.ssh/id_ed25519.pub

Шаг 2.4

Добавьте ключ в GitHub:

Откройте Settings (справа сверху) → SSH and GPG keys (в левом меню) → New SSH key.

Вставьте скопированный ключ в поле Key, дайте ему понятное название (например, University Laptop).

Шаг 2.5

Проверьте подключение:

ssh -T git@github.com

Ожидаемый ответ:

Hi username! You've successfully authenticated, but GitHub does not provide shell access.

📖 Документация: [GitHub Docs — Подключение к GitHub по SSH (на русском)](https://docs.github.com/ru/authentication/connecting-to-github-with-ssh)

Задание 3. Первый репозиторий

Шаг 3.1

На GitHub создайте новый публичный репозиторий:

Название: devops-course-2026

Поставьте галочку Add a README file

Нажмите Create repository

Шаг 3.2

Клонируйте репозиторий на локальную машину (используйте SSH-адрес, который выдает GitHub):

git clone git@github.com:ваш_username/devops-course-2026.git
cd devops-course-2026

Шаг 3.3

Создайте файл about_me.md (можно через терминал touch about_me.md или в редакторе кода) и заполните его:

# Обо мне

- ФИО: Иванов Иван
- Группа: ЭФБО
- Технологии, которые хочу освоить в этом курсе:
  1. Docker
  2. CI/CD (GitHub Actions)
  3. Linux (Bash)

Шаг 3.4

Посмотрите статус репозитория:

git status

Обратите внимание: файл подсвечен красным — он пока не отслеживается Git (Untracked).

Шаг 3.5

Добавьте файл в индекс (staging area) и создайте коммит:

git add about_me.md
git commit -m "Add about_me.md with student info"

Шаг 3.6

Отправьте изменения на удалённый сервер (GitHub):

git push origin main

Шаг 3.7

Обновите страницу репозитория на GitHub и убедитесь, что файл там появился.

📖 Документация: [Pro Git Book — Основы Git (на русском)](https://git-scm.com/book/ru/v2/%D0%9E%D1%81%D0%BD%D0%BE%D0%B2%D1%8B-Git)

🏠 Подготовка к следующему занятию

Теория: Прочитайте статью [Стандарты групповой разработки в GitFlow-команде (Хабр)](https://habr.com/ru/companies/lad_/articles/868212/).

Подготовьте устный ответ на вопрос: «Почему в реальной командной разработке нельзя просто писать всё в ветку main?»

Практика:

Создайте в вашем репозитории файл goals.md и опишите 3 конкретные цели, которые вы ставите перед собой на этот семестр.

Сделайте коммит и запушьте изменения.

Установите VS Code (если ещё не установлен), откройте в нём папку репозитория и изучите встроенную панель Source Control (значок ветки слева).

❓ Контрольные вопросы (для самопроверки)

Какую главную проблему решает культура DevOps?

Расшифруйте аббревиатуру CALMS и назовите её компоненты.

В чём разница между git add и git commit?

Зачем нужен SSH-ключ и почему он безопаснее/удобнее постоянного ввода пароля?

Что означают слова origin и main в команде git push origin main?

Назовите любые две из четырёх метрик DORA.