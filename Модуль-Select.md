# Описание
Селект представляет из себя "стандартный" селект, только с возможностью кастомизирования через CSS стили.

**Оглавление**

* [Пример инициализациии через JS](#js-initialization)
* [Пример инициализациии через HTML](#html-initialization)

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