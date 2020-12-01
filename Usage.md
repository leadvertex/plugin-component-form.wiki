## С чего начать?

Компонент позволяет создавать формы плагина для Leadvertex.
Работа осуществляется с тремя основными компонентами:
- полями
- группой полей - в данном компоненте содержится массив полей
- форма плагина - его можно считать основным, в нем используются остальные компоненты

Рассмотрим каждый компонентам подробнее.

### Form - форма

Форма это объект класса `\Leadvertex\Plugin\Components\Form\Form`.
С его помощью можно создать формы для плагина. Данный класс можно считать основным, в нем используются остальные компоненты.

Конструктор класса `\Leadvertex\Plugin\Components\Form\Form` принимает:
- `title` - название формы, тип `string`
- `description` - описание формы, тип `string`
- `groups` - массив объектов класса `\Leadvertex\Plugin\Components\Form\FieldGroup`
- `button` - название кнопки, тип `string`

Так же все поля, принимаемые классом `Form` в конструктор, могут быть типа [`callable`](https://www.php.net/manual/language.types.callable.php)

Давайте по пробуем создать простую форму:
```php
$title = 'Form_title';
$description = 'Form description';
$fieldGroups = [
    // тут массив объектов класса \Leadvertex\Plugin\Components\Form\FieldGroup, пока опустим его объявление.
];
$button = 'Save';

$form = new Form(
    $title,
    $description,
    $fieldGroups,
    $button
);
```

Как видно в примере, для того, что-бы создать форму, достаточно передать в конструктор строки `title`, `description` и `button`. А так же объект класса \Leadvertex\Plugin\Components\Form\FieldGroup.

### FieldGroup - группа полей

Класс `\Leadvertex\Plugin\Components\Form\FieldGroup`, используется в `Form` и с его помощью, можно реализовать группу полей для формы. 
На форме, группа будет выглядеть, как отдельная вкладка со своим названием, содержащая описание и поля.

Конструктор класса `\Leadvertex\Plugin\Components\Form\Form` принимает:
- `title` - название группы полей, тип `string`
- `description` - описание формы, тип `string`
- `fields` - массив полей

Давайте по пробуем создать простую группу полей:
```php
$title = 'Group_title';
$description = 'Group description';
$fields = [
    // тут массив полей, пока опустим его объявление.
];

$fieldGroup = new FieldGroup(
    $title,
    $description,
    $fields
);
```

Как видно в примере, для того, что-бы создать форму, достаточно передать в конструктор строки `title`, `description` и `button`. А так же массив полей.

### Field - поле