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

Texlive - это один из дистрибутивов системы LaTeX. Если латех уже установлен, то заново его ставить не надо.
Texmaker - это редактор для теховских файлов. Для новичков в техе мы советуем попробовать его, а дальше выбрать один из многих-многих по вкусу.

# Настройка XeLaTeX и сборка первого файла!

Заходим в настройки / настроить техмэйкер!

![Кнопка с настройками]( )

Приписываем к строчке ```pdflatex -synctex=1 -interaction=nonstopmode %.tex``` приписочку xe  ```xelatex -interaction=nonstopmode %.tex```

![Изменение строки](https://github.com/FUlyankin/LaTeX/blob/master/settings_instruction/options_2.png)
![Изменение строки два](https://github.com/FUlyankin/LaTeX/blob/master/settings_instruction/options_3.png)



