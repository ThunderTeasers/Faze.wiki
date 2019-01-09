## Описание
Tooltip представляет из себя элемент, который появляется сбоку(с любого из четырех) от элемента и содержит текст-подсказку.

## Пример с инициализацией в JS
В JS:
```javascript
Faze.add({
  pluginName: 'TooltipExample',
  condition: document.querySelectorAll('.informer').length,
  callback: () => {
    for (const informerNode of document.querySelectorAll('.informer')) {
      new Faze.Tooltip(informerNode);
    }
  }
});
```

В HTML:
```HTML
<div class="informer" data-faze-tooltip-text="Я подсказка!">Наведите для подсказки</div>
```

## Пример с инициализацией через HTML
```HTML
<div data-faze="tooltip" data-faze-tooltip-text="Текст подсказки" data-faze-tooltip-side="top">
  Блок с подсказкой
</div>
```

### Доступные модули
[[Tooltip|Модуль Tooltip]]