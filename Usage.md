## С чего начать?

Компонент позволяет создавать формы плагина для Leadvertex.
Работа осуществляется с тремя основными компонентами:
- полями
- группой полей - в данном компоненте содержится массив полей
- форма плагина - его можно считать основным, в нем используются остальные компоненты

Рассмотрим каждый компонентам подробнее.

### Field - поле

Поле это объект класса, который наследуется от `\Leadvertex\Plugin\Components\Form\FieldDefinitions\FieldDefinition`.

Список данных классов:

- `BooleanDefinition` - чекбокс.
- `FloatDefinition` - число с плавающей запятой.
- `IntegerDefinition` - целое число.
- `StringDefinition` - текст.
- `PasswordDefinition` - текстовое поле, которое принимает значение `string`, которое будет проверено в соответствии с правилами пароля.
- `MarkdownDefinition` - текстовое поле, которое поддерживает [Markdown](#Markdown).
- `FileDefinition` - URI, по которому можно получить необходимый файл.
- `ListOfEnumDefinition` - может иметь пул статических значений и пул динамических значений.
Для статических значений вам необходимо настроить пул `StaticValues`.
Для динамических значений вам необходимо настроить пул `DynamicValues`.

Все классы, из списка выше, кроме `\Leadvertex\Plugin\Components\Form\FieldDefinitions\ListOfEnumDefinition`, принимают в конструктор:
- `title` - название поля, тип `string`
- `description` - описание поля, тип `string` (может быть `null`)
- `validator` - функция для валидации данных, тип [`callable`](https://www.php.net/manual/language.types.callable.php)
- `default` - значение по-умолчанию (если не передать, будет `null`)

Особенности класса [`ListOfEnumDefinition`](#ListOfEnumDefinition) будут рассмотрены дальше.

Давайте по пробуем написать простое поле:
```php
$field = new \Leadvertex\Plugin\Components\Form\FieldDefinitions\IntegerDefinition(
    'Field_title',
    'Field description',
    function ($value) {
        $errors = [];
        if ($value < 0) {
            $errors[] = 'Value should not be negative';
        }
        return $errors;
    }, 
    10
);
```

Как видно в примере, для того, что-бы создать поле, достаточно передать в конструктор строки `title`, `description`, функцию `validator`, и при необходимости значение по-умолчанию. 

### FieldGroup - группа полей

Класс `\Leadvertex\Plugin\Components\Form\FieldGroup`, используется в `Form` и с его помощью, можно реализовать группу полей для формы. 
На форме, группа будет выглядеть, как отдельная вкладка со своим названием, содержащая описание и поля.

Конструктор класса `\Leadvertex\Plugin\Components\Form\Form` принимает:
- `title` - название группы полей, тип `string`
- `description` - описание формы, тип `string` (может быть `null`)
- `fields` - массив полей

Давайте по пробуем создать простую группу полей, для этого, сначала создадим несколько полей, аналогично примеру выше:

```php
$loginField = new \Leadvertex\Plugin\Components\Form\FieldDefinitions\StringDefinition(
    'Login',
    null,
    function ($value) {
        $errors = [];
         if (!is_scalar($value)) {
             $errors[] = 'Invalid string';
         }
        return $errors;
    }
);
$passField = new \Leadvertex\Plugin\Components\Form\FieldDefinitions\PasswordDefinition(
    'Password',
    'Password description',
    function ($value) {
        $errors = [];
        if (mb_strlen($value) < 6) {
            $errors[] = 'Password too short';
        }
        return $errors;
    }
);
```

А теперь создадим группу полей:

```php
$title = 'Authorization';
$description = 'Authorization description';
$fields = [
    'login' => $loginField,
    'password' => $passField
];

$authorizationGroup = new \Leadvertex\Plugin\Components\Form\FieldGroup(
    $title,
    $description,
    $fields
);
```

Как видно в примере, для того, что-бы создать форму, достаточно передать в конструктор строки `title`, `description` и `button`. А так же массив полей.

### Form - форма

Форма это объект класса `\Leadvertex\Plugin\Components\Form\Form`.
С его помощью можно создать формы для плагина. Данный класс можно считать основным, в нем используются остальные компоненты.

Конструктор класса `\Leadvertex\Plugin\Components\Form\Form` принимает:
- `title` - название формы, тип `string`
- `description` - описание формы, тип `string` (может быть `null`)
- `groups` - массив объектов класса `\Leadvertex\Plugin\Components\Form\FieldGroup`
- `button` - название кнопки, тип `string`

Давайте по пробуем создать простую форму, используя созданную ранее группу полей:
```php
$title = 'Form_title';
$description = 'Form description';
$fieldGroups = [
    'authorization' => $authorizationGroup
];
$button = 'Sing in';

$form = new \Leadvertex\Plugin\Components\Form\Form(
    $title,
    $description,
    $fieldGroups,
    $button
);
```

Как видно в примере, для того, что-бы создать форму, достаточно передать в конструктор строки `title`, `description` и `button`. А так же объект класса `\Leadvertex\Plugin\Components\Form\FieldGroup`.

Все поля, принимаемые классом `Form` в конструктор, могут быть типа [`callable`](https://www.php.net/manual/language.types.callable.php)

Напишем пример формы, используя компонент для переводов [`plugin-component-translations`](https://github.com/leadvertex/plugin-component-translations):
```php
$form = new Form(
    fn() => Translator::get('settings', 'form_title'),
    fn() => Translator::get('settings', 'form_description'),
    [
        'authorization' => new FieldGroup(
            Translator::get('settings', 'name_title'),
            Translator::get('settings', 'name_description'),
            [
                'login' => new StringDefinition(
                    'Login',
                    null,
                    function ($value) {
                        $errors = [];
                        if (!is_scalar($value)) {
                            $errors[] = 'Invalid string';
                        }
                        return $errors;
                    }
                ),
                'password' => new PasswordDefinition(
                    'Password',
                    'Password description',
                    function ($value) {
                        $errors = [];
                        if (mb_strlen($value) < 6) {
                            $errors[] = 'Password too short';
                        }
                        return $errors;
                    }
                )
            ]
        )
    ],
    Translator::get('settings', 'button_sing_in')
);
```

Подробнее о компонент для переводов в документации по [ссылке](https://github.com/leadvertex/plugin-component-translations), а сейчас уточним, что метод `get` класса `Translator`, возвращает строку.

В примере, в конструктор `Form` передаются поля `$title`, `$description` и `$button`, как `callback-функции`, которые возвращают перевод. 
Данные `callback-функции` выполняются, непосредственно, когда будет запрошен вывод формы, это позволяет, например, получить перевод, непосредственно перед выводом формы, когда плагин уже настроен и знает выбранный пользователем язык. Если в данные поля, передать просто перевод, как например, `title` в конструктор `FieldGroup`, в таком случае, в данные поля будут записаны переводы для языка по-умолчанию, так как выполнится код в момент конфигурации плагина, то есть когда плагин еще не настроен, а значит не знает какой язык выберет пользователь. Поле `$fieldGroups` тоже может быть `callable`, если необходимо формировать группу непосредственно перед выводом формы. Это может быть полезно, когда у плагина несколько форм, и вторая форма формируется исходя из настроек, переданных в первой форме.