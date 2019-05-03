# Описание
Модуль представляет из себя "стандартный" select, с возможностью кастомизирования через CSS стили. И навешиванием пользовательских методов на события совершаемые с ним.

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
  pluginName: 'SelectExample',
  condition: document.querySelectorAll('.js-select').length,
  callback: () => {
    new Faze.Select(document.querySelector('.js-select'));
  },
});
```

HTML код:
```HTML
<div class="js-select">
  <div class="faze-title">Селект</div>
  <div class="faze-body">
    <div class="faze-option">Выбор 1</div>
    <div class="faze-option">Выбор 2</div>
    <div class="faze-option">Выбор 3</div>
  </div>
</div>
```

<a id="js-initialization-params"></a>
## Параметры инициализации
### name
**Описание:** имя для _input[type="hidden"]_, задается при необходимости его использования. Если не задавать значение, input не будет создаваться.

**Тип:** string

**По умолчанию:** undefined

### default
**Описание:** флаг, указывающий на то, нужно ли селекту первичное значение("Выберите..."). Если задано **true** то нужно.

**Тип:** bool

**По умолчанию:** true

### positionTopOffset
**Описание:** сдвиг тела селекта от верхнего края заголовка, например для отображения там стрелочки.

**Тип:** number

**По умолчанию:** 0

### callbacks -> created
**Описание:** пользовательская функция, исполняющаяся при создании

**Аргументы:** _CallbackData_

**По умолчанию:** undefined

### callbacks -> changed
**Описание:** пользовательская функция, исполняющаяся при выборе другой опции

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

### value
**Описание:** выбранное значение

**Тип:** string | null

### selectedOption
**Описание:** Выбранная опция

**Тип:** HTMLElement | null

<a id="html-initialization"></a>
# Пример инициализации через HTML

HTML код:
```HTML
<div class="faze-select" data-faze="select">
  <div class="faze-title">Селект</div>
  <div class="faze-body">
    <div class="faze-option">Выбор 1</div>
    <div class="faze-option">Выбор 2</div>
    <div class="faze-option">Выбор 3</div>
  </div>
</div>
```

<a id="html-initialization-params"></a>
## Параметры инициализации
### data-faze-select-name
**Описание:** имя для _input[type="hidden"]_, задается при необходимости его использования. Если не задавать значение, input не будет создаваться.

**По умолчанию:** ''

### data-faze-select-default
**Описание:** флаг, указывающий на то, нужно ли селекту первичное значение("Выберите..."). Если задано **true** то нужно.

**По умолчанию:** 'true'

### data-faze-select-position-top-offset
**Описание:** сдвиг тела селекта от верхнего края заголовка, например для отображения там стрелочки.

**По умолчанию:** '0'