![img](http://hugeinc.github.io/styleguide/images/gif5.gif)

## Как они работают

Функциональность модулей представляет собой комбинацию:

- Конфигурация и содержимое внутри _data.json;
- HTML из файлов .jade;
- CSS из .sass (или выбранного вами препроцессора);
- Структура папок;
- Javascript (необязательно).

![img](http://hugeinc.github.io/styleguide/images/gif3.gif)

## Состав

### Папки и файлы

Правило именования: order + _ + module-id 
example: 1_introduction

Модули и порядок меню вытекают из этого правила именования.

Файлы .jade и css должны следовать одной и той же папке:

```
Folder: 1_introduction  
        /_introduction.jade  
        /_introduction.sass
```

### _data.json

В этом файле вы можете установить модуль и его содержимое. Правило:

```
{
    "id": "Unique module id, same name as folder but without the order numbers",
    "name": "Module name, shown in menu and module title",
    "scripts": ["Javascript file(s) path is optional"],
    "items": "object, array, ou any type of data that will be held as the modules contents"
}
```

Пример:

```
// Folder: 2_colors
{
    "id": "colors",
    "name": "Colors",
    "items": {
        "intro": ["Huge have two main colors: Magenta and Black."],
        "colors": [
            {
                "className": "bg-magenta"
            },
            {
                "className": "bg-black"
            },
            {
                "className": "bg-grey"
            },
            {
                "className": "bg-blue"
            }
        ]
    }
}
```

### нефрит

Джейд - один из самых простых способов написания HTML. Это позволяет использовать логику программирования для более точного написания HTML. Чтобы узнать больше, [нажмите здесь](http://jade-lang.com/) .

Все данные из файла _data.json будут доступны в файле .jade в качестве переменных.

### Стили CSS

Эти проекты поддерживают SASS, LESS и Stylus. Выберите один и используйте файл с соответствующим расширением.

Таблица стилей модуля будет автоматически загружена.