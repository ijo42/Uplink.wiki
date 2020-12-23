# Welcome to the Uplink wiki!
Для начала вам потребуется создать Discord ПРИЛОЖЕНИЕ (https://discordapp.com/developers/applications/)
Далее скачайте мод с [CurseForge](https://www.curseforge.com/minecraft/mc-mods/uplink)
После запуска клиента в папке config появляться файл Uplink.json (Что такое JSON можно узнать [тут](https://google.com/search?q=JSON))
***
## Config
 _Параметр_ clientId отвечает за используемое приложение,взять этот id можно из консоли разработчика Discord

 smallDataUid - Uid маленькой иконки (рекомендуется ставить название проекта)

 hideUnkownIPs - при значении true, IP не внесённые в белый список будут отображаться как _unknown-server_

 _Блок_ displayUrls отвечает за ссылки до *.json ресурсов
***
Загружаем на сайт данные файлы (https://github.com/ijo42/Uplink/tree/data/data ) 
Заходим в конфиг в который создался ранее и меняем ссылки на свой
***
## displayUrls
    "gui": "https://raw.githubusercontent.com/ijo42/Uplink/data/data/gui/en.json",
    "server": "https://raw.githubusercontent.com/ijo42/Uplink/data/data/server/",
    "small": "https://raw.githubusercontent.com/ijo42/Uplink/data/data/small/"
***

Более подробно рассказывается в англоязычных статьях, рекомендую к прочтению [[EN] Discord App setup](https://github.com/ijo42/Uplink/wiki/%5BEN%5D-Discord-App-setup)