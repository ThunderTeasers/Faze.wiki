# Описание
Faze.Page представляет из себя обертку, которая навешивается на DOM элемент содержащий элементы, снизу создается кнопка, при нажатии на которую в него будут добавляться новые, динамически подгруженные, элементы.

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
  pluginName: 'PageExample',
  condition: document.querySelectorAll('.js-page').length,
  callback: () => {
    new Faze.Page(document.querySelector('.js-page'), {
      offset: 4,
      quantity: 4,
      tableName: "item",
      modules: {
        get: 111222,
      },
      selectors: {
        items: ".js-page .item",
      },
    });
  }
});
```

HTML код:
```HTML
<div class="js-page">
  <div class="item">Элемент 1</div>
  <div class="item">Элемент 2</div>
  <div class="item">Элемент 3</div>
  <div class="item">Элемент 4</div>
</div>
```

<a id="js-initialization-params"></a>
## Параметры инициализации
### offset
**Описание:** сдвиг изначальной выборки элементов(чаще всего равен quantity)

**Тип:** number

**По умолчанию:** 10

### quantity
**Описание:** количество подгружаемых элементов за одно нажатие кнопки

**Тип:** number

**По умолчанию:** 10

### tableName
**Описание:** префикс таблицы в Plarson

**Тип:** string

**По умолчанию:** ''

### modifyPath
**Описание:** нужно ли изменять путь по сайту(через HTML5 history)

**Тип:** boolean

**По умолчанию:** false

### modules -> get
**Описание:** ID модуля который запрашиваем для новых элементов в Plarson

**Тип:** number

**По умолчанию:** -

### selectors -> items
**Описание:** CSS селектор для выборки элементов в ответе от сервера

**Тип:** string

**По умолчанию:** '.item'

### callbacks -> created
**Описание:** пользовательская функция, исполняющаяся при создании

**Тип:** function

**По умолчанию:** undefined

### callbacks -> loaded
**Описание:** пользовательская функция, исполняющаяся после загрузки очередной порции элементов

**Тип:** function

**По умолчанию:** undefined

### texts -> buttonIdle
**Описание:** текст, отображаемый на кнопке в состоянии покоя

**Тип:** string

**По умолчанию:** 'Показать ещё'

### texts -> buttonLoading
**Описание:** текст, отображаемый на кнопке в состоянии загрузки

**Тип:** string

**По умолчанию:** 'Загрузка...'

<a id="html-initialization"></a>
# Пример инициализации через HTML

HTML код:
```HTML
<div class="js-page" data-faze="page" data-faze-page-modules-get="##main-Module##" data-faze-page-table_name="item">
  <div class="item">Элемент 1</div>
  <div class="item">Элемент 2</div>
  <div class="item">Элемент 3</div>
  <div class="item">Элемент 4</div>
</div>
```

<a id="html-initialization-params"></a>
## Параметры инициализации
### data-faze-page-offset
**Описание:** сдвиг изначальной выборки элементов(чаще всего равен quantity)

**По умолчанию:** '10'

### data-faze-page-quantity
**Описание:** количество подгружаемых элементов за одно нажатие кнопки

**По умолчанию:** '10'

### data-faze-page-modify_path
**Описание:** нужно ли изменять путь по сайту(через HTML5 history)

**По умолчанию:** 'false'

### data-faze-page-table_name
**Описание:** префикс таблицы в Plarson

**По умолчанию:** ''

### data-faze-page-modules-get
**Описание:** ID модуля который запрашиваем для новых элементов в Plarson

**По умолчанию:** ''

### data-faze-page-selectors-items
**Описание:** CSS селектор для выборки элементов в ответе от сервера

**По умолчанию:** '.item'