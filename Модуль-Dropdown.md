# Описание
Дропдаун из себя представляет "шапку" при нажатии на которую снизу появляется "тело".

**Оглавление**

* [Пример инициализациии через JS](#js-initialization)
  * [Параметры инициализации](#js-initialization-params)
* [Пример инициализациии через HTML](#html-initialization)
  * [Параметры инициализации](#html-initialization-params)

<a id="js-initialization"></a>
# Пример инициализации через JS
JS код:
```javascript
Faze.add({
  pluginName: 'DropdownExample',
  condition: document.querySelectorAll('.faze-dropdown').length,
  callback: () => {
    new Faze.Dropdown(document.querySelector('.faze-dropdown'));
  }
});
```

HTML код:
```HTML
<div class="faze-dropdown">
  <div class="faze-title">Дропдаун</div>
  <div class="faze-body">Тело дропдауна</div>
</div>
```

<a id="js-initialization-params"></a>
## Параметры инициализации
### strictPosition
**Описание:** считать ли сдвиг не только снизу заголовка, но еще и со сдвигом страницы(_очень редкий кейс_).

**Тип:** boolean

**По умолчанию:** false

### positionTopOffset
**Описание:** сдвиг тела селекта от верхнего края заголовка, например для отображения там стрелочки.

**Тип:** number

**По умолчанию:** 0

### callbacks -> created
**Описание:** пользовательская функция, исполняющаяся при создании

**Аргументы:** _CallbackData_

**По умолчанию:** undefined

### callbacks -> opened
**Описание:** пользовательская функция, исполняющаяся при открытии селекта

**Аргументы:** _CallbackData_

**По умолчанию:** undefined

## CallbackData

### title
**Описание:** DOM элемент заголовка селекта

**Тип:** HTMLElement

### body
**Описание:** DOM элемент тела селекта

**Тип:** HTMLElement

<a id="html-initialization"></a>
# Пример инициализации через HTML

HTML код:
```HTML
<div class="faze-dropdown" data-faze="dropdown">
  <div class="faze-title">Дропдаун</div>
  <div class="faze-body">Тело дропдауна</div>
</div>
```

<a id="html-initialization-params"></a>
## Параметры инициализации

### data-faze-dropdown-strict-position
**Описание:** считать ли сдвиг не только снизу заголовка, но еще и со сдвигом страницы

**По умолчанию:** 'true'

### data-faze-dropdown-position-top-offset
**Описание:** сдвиг тела селекта от верхнего края заголовка, например для отображения там стрелочки.

**По умолчанию:** '0'