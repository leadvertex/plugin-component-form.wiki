# Оглавление
- [С чего начать?](#letsStart)
   - [Field - поле](#Field)
   - [FieldGroup - группа полей](#FieldGroup)
   - [Form - форма](#aboutForm)
- [Класс ListOfEnumDefinition](#ListOfEnumDefinition)
   - [Класс StaticValues](#StaticValues)
   - [Класс DynamicValues](#DynamicValues)
   - [Класс Limit](#Limit)
- [Класс FieldGroup](#FieldGroup)
- [Класс From](#FieldGroup)
## С чего начать? <a name="letsStart"></a>

Компонент позволяет создавать формы плагина для Leadvertex.
Работа осуществляется с тремя основными компонентами:
- полями
- группой полей - в данном компоненте содержится массив полей
- форма плагина - его можно считать основным, в нем используются остальные компоненты

Рассмотрим каждый компонентам подробнее.

### Field - поле <a name="Field"></a>

Поле это объект класса, который наследуется от [`\Leadvertex\Plugin\Components\Form\FieldDefinitions\FieldDefinition`](#FieldDefinition).

Список данных классов:

- `BooleanDefinition` - чекбокс.
- `FloatDefinition` - число с плавающей запятой.
- `IntegerDefinition` - целое число.
- `StringDefinition` - текст.
- `PasswordDefinition` - текстовое поле, которое принимает значение `string`, которое будет проверено в соответствии с правилами пароля.
- `MarkdownDefinition` - текстовое поле, которое поддерживает [TUI markdown](https://nhn.github.io/tui.editor/latest/tutorial-example15-editor-with-all-plugins "TUI markdown") со всеми плагинами.
- `FileDefinition` - URI, по которому можно получить необходимый файл.
- `ListOfEnumDefinition` - список значений. Может иметь статический или динамических список.
Для статических значений вам необходимо настроить [`StaticValues`](#StaticValues).
Для динамических значений вам необходимо настроить [`DynamicValues`](#DynamicValues).
Подробнее о классе [`ListOfEnumDefinition`](#ListOfEnumDefinition) в соответствующем разделе.

Все классы, из списка выше, кроме `\Leadvertex\Plugin\Components\Form\FieldDefinitions\ListOfEnumDefinition`, принимают в конструктор:
- `title` - название поля, тип `string`
- `description` - описание поля, тип `string` (может быть `null`)
- `validator` - функция для валидации данных, тип [`callable`](https://www.php.net/manual/language.types.callable.php)
- `default` - значение по-умолчанию (если не передать, будет `null`)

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

### FieldGroup - группа полей <a name="FieldGroup"></a>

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

### Form - форма <a name="aboutForm"><a/>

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

## Класс `ListOfEnumDefinition` <a name="ListOfEnumDefinition"><a/>

Класс `ListOfEnumDefinition` реализует поле `ListOfEnum`.

Конструктор данного класса принимает:
- `title` - название поля, тип `string`
- `description` - описание поля, тип `string` (может быть `null`)
- `validator` - функция для валидации данных, тип [`callable`](https://www.php.net/manual/language.types.callable.php)
- `valuesList` - список значений для поля, тип `\Leadvertex\Plugin\Components\Form\FieldDefinitions\ListOfEnum\Values\ValuesListInterface`, который реализуют классы [`\Leadvertex\Plugin\Components\Form\FieldDefinitions\ListOfEnum\Values\StaticValues`](#StaticValues) и [`\Leadvertex\Plugin\Components\Form\FieldDefinitions\ListOfEnum\Values\DynamicValues`](#DynamicValues)
- `limit` - лимит для выбранных значений в поле, тип [`\Leadvertex\Plugin\Components\Form\FieldDefinitions\ListOfEnum\Limit`](#Limit) (может быть `null`)
- `default` - значение по-умолчанию (если не передать, будет `null`)

### Класс `StaticValues` <a name="StaticValues"><a/>

Объект класса `StaticValues` содержит в себе массив полей, каждое из которых имеет название и группу.
Напишем простое поле `ListOfEnumDefinition`, используя `StaticValues`:
```php
$staticValues = new StaticValues([
    "static_1" => [ 
        'title' => 'Value1',
        'group' => 'Group1'
    ],
    "static_2" => [ 
        'title' => 'Value2',
        'group' => 'Group1'
    ],
    "static_3" => [ 
        'title' => 'Value3',
        'group' => 'Group2'
    ],
]);
```

### Класс `DynamicValues` <a name="DynamicValues"><a/>

Объект класса `DynamicValues` содержит в себе массив полей, каждое из которых имеет название и группу.
Напишем простое поле `ListOfEnumDefinition`, используя `DynamicValues`:
```php
$staticValues = new DynamicValues('http://example.com/getDynamicList');
```
По ссылке должен возвращаться массив полей, каждое из которых имеет название и группу.
Для этого, вы можете написать свой класс, который должен реализовывать интерфейс [`AutocompleteInterface`](#AutocompleteInterface)

### Класс `Limit` <a name="Limit"><a/>

Объект класса `\Leadvertex\Plugin\Components\Form\FieldDefinitions\ListOfEnum\Limit` необходим для добавления ограничений в `ListOfEnumDefinition`.
Конструктор принимает:
- `min` - минимальное число значений из списка, тип `int` (может быть `null`)
- `max` - максимальное число значений из списка, тип `int` (может быть `null`)

Создадим простой объект класса `Limit`:
```php
$limit = new Limit(1, 5);
```

В классе реализованы методы:
- `public function getMin(): ?int` - геттер поля `min`
- `public function getMax(): ?int` - геттер поля `max`
- `public function jsonSerialize()` - сериализует объект в значение, которое изначально может быть сериализовано функцией json_encode()

## Реализация поля `ListOfEnum` <a name="ListOfEnum"><a/>

Как вы могли понять, реализация поля `ListOfEnum` выглядит одинакого для `StaticValues` и `DynamicValues`, разница только в реализации самих `StaticValues` и `DynamicValues`. Напишем простое поле `ListOfEnum`:
```php
$title = 'Field_title';
$description = 'Field description';
$validator = function ($values, ListOfEnumDefinition $definition) 
{
   $limit = $definition->getLimit();

   $errors = [];

   if (!is_null($values) && !is_array($values))
   {
      $errors[] = Translator::get('settings', 'LIST_OF_ENUM_VALIDATION_INVALID_ARGUMENT');
      return $errors;
   }

   if (is_null($values))
   {
      $values = [];
   }

   if ($limit)
   {
      if ($limit->getMin() && (count($values) < $limit->getMin())) {
         $errors[] = 'Выбрано меньше, чем минимальное {$limit->getMin()]}';
      }

      if ($limit->getMax() && count($values) > $limit->getMax()) {
         $errors[] = 'Выбрано больше, чем максимальное {$limit->getMax()]}';
      }
   }

   return $errors;
};
$valuesList = new StaticValues([
    "static_1" => [ 
        'title' => 'Value1',
        'group' => 'Group1'
    ],
    "static_2" => [ 
        'title' => 'Value2',
        'group' => 'Group1'
    ],
    "static_3" => [ 
        'title' => 'Value3',
        'group' => 'Group2'
    ],
]);
$limit = new Limit(1, 2);
$default = [static_1];

$field = new ListOfEnumDefinition(
    $title,
    $description,
    $validator, 
    $valuesList,
    $limit,
    $default
);
```

## Класс FieldGroup <a name="FieldGroup"><a/>

## Класс Form <a name="Form"><a/>
