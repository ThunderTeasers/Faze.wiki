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