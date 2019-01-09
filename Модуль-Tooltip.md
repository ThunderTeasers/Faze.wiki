## Описание
Tooltip представляет из себя элемент, который появляется сбоку(с любого из четырех) от элемента и содержит текст-подсказку.

## Пример
В JS:
```javascript
  Faze.add({
    pluginName: 'ProductTooltips',
    condition: document.querySelectorAll('.informer').length,
    callback: () => {
      for (const informer of document.querySelectorAll('.informer')) {
        new Faze.Tooltip(informer);
      }
    }
  });
```

В HTML:
```HTML
  <div class="informer" data-faze-tooltip-text="Я подсказка!">Наведите для подсказки</div>
```