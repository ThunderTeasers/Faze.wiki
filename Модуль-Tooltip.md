# Описание
Tooltip представляет из себя элемент, который появляется сбоку(с любого из четырех) от элемента и содержит текст-подсказку.

**Оглавление**

* [Пример с инициализацией через JS](#js-initialization)
  * [Параметры инициализации](#js-initialization-params)
* [Пример с инициализацией через HTML](#html-initialization)
  * [Параметры инициализации](#html-initialization-params)

<a id="js-initialization"></a>
# Пример с инициализацией через JS
В JS:
```javascript
Faze.add({
  pluginName: 'TooltipExample',
  condition: document.querySelectorAll('.informer').length,
  callback: () => {
    for (const informerNode of document.querySelectorAll('.informer')) {
      new Faze.Tooltip(informerNode, {
        text: 'Я подсказка!',
        side: 'top',
        callbacks: {
          opened: () => {
            console.log('Открытие тултипа');
          },
        },
      });
    }
  }
});
```

В HTML:
```HTML
<div class="informer">Наведите для подсказки</div>
```

<a id="js-initialization-params"></a>
## Параметры инициализации
### text
**Описание:** текст подсказки

**Тип:** string

**По умолчанию:** ''

### side
**Описание:** сторона с которой должена появляться подсказка

**Тип:** string, может содержать только значения - _'top', 'right', 'bottom', 'left'_

**По умолчанию:** 'bottom'

### margin
**Описание:** отступ от выбранной стороны(side) в пикселях

**Тип:** number

**По умолчанию:** 

### callbacks - opened
**Описание:** пользовательская функция, срабатывающая при показе тултипа

**Аргументы:** отсутствуют

**По умолчанию:** undefined

<a id="html-initialization"></a>
# Пример с инициализацией через HTML
```HTML
<div data-faze="tooltip" data-faze-tooltip-text="Текст подсказки" data-faze-tooltip-side="top">
  Блок с подсказкой
</div>
```

<a id="html-initialization-params"></a>
## Параметры инициализации
### data-faze-tooltip-text
**Описание:** текст подсказки

**По умолчанию:** ''

### data-faze-tooltip-side
**Описание:** сторона с которой должена появляться подсказка

**По умолчанию:** 'bottom'