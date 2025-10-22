ОТЧЕТ ПО ЛАБОРАТОРНОЙ РАБОТЕ № 2
Студент: Свиридов Валерий Геннадьевич
Группа: НПИбд-02-25
 
 Цель: изучение идеологии и применения средств контроля версий, приобретение
практических навыков по работе с системой контроля версий git.

##1) Базовая настройка git.
Сделаю предварительную конфигурацию git. Открою терминал и введу
следующие команды, указав имя и e-mail.
 git config --global user.name "<VALERI SVIRIDOV>"
 git config --global user.email "<1032252368@pfur.ru>"
Настрою utf-8 в выводе сообщений git:
 git config --global core.quotepath false
Задам имя начальной ветки (будем называть её master):
 git config --global init.defaultBranch master
Параметр autocrlf:
 git config --global core.autocrlf input
Параметр safecrlf:
 git config --global core.safecrlf warn
##2)Создание SSH-ключа
ssh-keygen -C "Valeri Sviridov <1032252368@pfur.ru>"
Для последующей идентификации пользователя на сервере репозиториев необходимо
сгенерировать пару ключей (приватный и открытый). Ключи сохранятся в каталоге
~/.ssh/.
 cat ~/.ssh/id_ed25519.pub | xclip -sel clip
Копирую из локальной консоли ключ в буфер обмена.
Далее необходимо загрузить сгенерированный открытый ключ. Для этого следует
зайти на сайт http://github.org/ под своей учётной записью и перейти в меню Setting .
После этого выбрать в боковом меню SSH and GPG keys и нажать кнопку New SSH
key.Вставлю ключ в появившееся на сайте поле и указываем для ключа имя (Title).
##3)Создание рабочего пространства и репозитория курса на основе шаблона
 mkdir -p ~/work/study/2025-2026/"Архитектура компьютера"
Создал каталог для предмета «Архитектура компьютера».
##4)Создание репозитория курса на основе шаблона.
Создал репазиторий на основе шаблона:
Перейдите на станицу репозитория с шаблоном курса
https://github.com/yamadharma/course-directory-student-template. Далее
выберите Use this template. В открывшемся окне задайте имя
репозитория (Repository name) study_2025–2026_arhpc и создайте
репозиторий (кнопка Create repository from template).
 cd ~/work/study/2025–2026/"Архитектура компьютера"
Открыл терминал и перешел в каталог курса
 git clone --recursive git@github.com:<user_name>/study_2025–2026_arh-pc.git arch-pc
Клонирую созданный репозиторий
##5)Настройка каталога курса.
 cd ~/work/study/2025-2026/"Архитектура компьютера"/arch-pc
Перешел в каталог курса
 echo arch-pc > COURSE
 make prepare
Создал необходимые каталоги:
 git add .
 git commit -am 'feat(main): make course structure'
 git push
 Отправил файлы на сервер
##6)Задание для самостоятельной работы.
1) Создал отчет по выполнению лабораторной работы в
соответствующем каталоге рабочего пространства
(labs/lab02/report).
2)Скопировал отчеты по выполнению предыдущих лабораторных работ в
соответствующие каталоги созданного рабочего пространства.
3) Загрузил файлы на github.
Вывод:
Приобрел практические навыки по работе с системой контроля версии git.
##Список литературы:
1. GDB: The GNU Project Debugger. — URL:
https://www.gnu.org/software/gdb/.
2. GNU Bash Manual. — 2016. — URL:
https://www.gnu.org/software/bash/manual/.
3. Midnight Commander Development Center. — 2021. — URL:
https://midnight-commander.
org/.
4. NASM Assembly Language Tutorials. — 2021. — URL:
https://asmtutor.com/.
5. Newham C. Learning the bash Shell: Unix Shell Programming. — O’Reilly
Media, 2005. —
354 с. — (In a Nutshell). — ISBN 0596009658. — URL:
http://www.amazon.com/Learningbash-Shell-Programming-
Nutshell/dp/0596009658.
6. Robbins A. Bash Pocket Reference. — O’Reilly Media, 2016. — 156 с. —
ISBN 978-1491941591.
7. The NASM documentation. — 2021. — URL:
https://www.nasm.us/docs.php.
8. Zarrelli G. Mastering Bash. — Packt Publishing, 2017. — 502 с. — ISBN
9781784396879.
9. Колдаев В. Д., Лупин С. А. Архитектура ЭВМ. — М. : Форум, 2018.
10. Куляс О. Л., Никитин К. А. Курс программирования на
ASSEMBLER. — М. : Солон-Пресс, 2017.
11. Новожилов О. П. Архитектура ЭВМ и систем. — М. : Юрайт, 2016.
12. Расширенный ассемблер: NASM. — 2021. — URL:
https://www.opennet.ru/docs/RUS/nasm/.
13. Робачевский А., Немнюгин С., Стесик О. Операционная система
UNIX. — 2-е изд. — БХВПетербург, 2010. — 656 с. — ISBN 978-5-
94157-538-1.
14. Столяров А. Программирование на языке ассемблера NASM для ОС
Unix. — 2-е изд. —
М. : МАКС Пресс, 2011. — URL:
http://www.stolyarov.info/books/asm_unix.
15. Таненбаум Э. Архитектура компьютера. — 6-е изд. — СПб. : Питер,
2013. — 874 с. —
(Классика Computer Science).
16. Таненбаум Э., Бос Х. Современные операционные системы. — 4-е
изд. — СПб. : Питер










