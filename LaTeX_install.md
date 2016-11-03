## О разных дистрибутивах!

### [Установка связки R - R-studio - LaTeX](https://github.com/bdemeshev/em301/wiki/R)

## Windows

* Установите [[Texlive|https://www.tug.org/texlive/acquire-netinstall.html]]

Texlive - это один из дистрибутивов системы LaTeX. Если латех уже установлен, то заново его ставить не надо. Вместо Texlive можно вполне установить конкурирующий дистрибутив латеха [[Miktex|http://miktex.org/howto/install-miktex]]. При выборе Miktex'а обязательно надо поставить все пакеты, для этого выбирайте не basic installer, а net installer. 
    
* При установке целесообразно отключить антивирус.
* От установки редактора TeXworks можно отказаться.
* Установите [[Texmaker|http://www.xm1math.net/texmaker/download.html]]

Texmaker - это редактор для теховских файлов. Для новичков в техе мы советуем попробовать его, а дальше выбрать один из многих-многих по вкусу.

## Mac

* Установите [[Mactex |https://tug.org/mactex/]]

* Установите [[Texmaker |http://www.xm1math.net/texmaker/]] 

Mactex - это один из дистрибутивов системы LaTeX. Если латех уже установлен, то заново его ставить не надо.
Texmaker - это редактор для теховских файлов. Для новичков в техе мы советуем попробовать его, а дальше выбрать один из многих-многих по вкусу.


## Linux (Ubuntu)


* Установите Texlive и Texmaker:

Нажмите ```Ctrl+Alt+T```, пропишите в консоли

       sudo apt-get install texlive-full texmaker

Подождите (долго, но намного меньше чем на Windows). LaTeX на вашем компе. Вы - восхитительны!

Texlive - это один из дистрибутивов системы LaTeX. Если LaTeX уже установлен, то заново его ставить не надо.
Texmaker - это редактор для теховских файлов. Для новичков в техе мы советуем попробовать его, а дальше выбрать один из многих-многих по вкусу.


# Настройка XeLaTeX и сборка первого файла!

Чтобы собрать в LaTeX свой первый документ, нужно проделать следующие дествия:  

* Заходим в настройки / настроить техмэйкер! Приписываем к строчке 

    ```pdflatex -synctex=1 -interaction=nonstopmode %.tex``` 

приписочку ```xe```. То есть получаем  

    ```xelatex -interaction=nonstopmode %.tex```

![Изменение строки](https://github.com/FUlyankin/LaTeX/blob/master/settings_instruction/options_2.png)
![Изменение строки два](https://github.com/FUlyankin/LaTeX/blob/master/settings_instruction/options_3.png)

* Для windows: Меняем в редакторе кодировку c windows-1251 на utf-8

![Кодировка](https://github.com/FUlyankin/LaTeX/raw/master/settings_instruction/options_4.png)

* Переводим Texmaker из режима "Быстрая сборка" в режим "XeLaTeX". Скачиваем файл [Hello, world]
(https://github.com/FUlyankin/LaTeX/raw/master/settings_instruction/fast_start.tex) в отдельную папку, жмём кнопку ```XeLaTeX ```, чтобы запустить сборку файла. После жмём кнопку ```Просмотр pdf```. В папке, в которую вы сохранили теховский файлик, появилась куча различных файлов! Что они означают вы узнаете на паре... 

![Кнопки для сборки](https://github.com/FUlyankin/LaTeX/blob/master/settings_instruction/options_5.png)

* Попробуйте поэкспериментировать со сменой шрифтов! Найдите шрифт своей мечты! Если что-то не работает, то срочно пишите мне!
