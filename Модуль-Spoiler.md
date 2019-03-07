# Описание
Спойлер представляет из себя заголовок и тело, тело раскрывается и закрывается при нажатии на заголовок.

**Оглавление**

* [Пример инициализациии через JS](#js-initialization)
* [Пример инициализациии через HTML](#html-initialization)

<a id="js-initialization"></a>
# Пример инициализации через JS
JS код:
```javascript
Faze.add({
  pluginName: 'SpoilerExample',
  condition: document.querySelectorAll('.js-spoiler').length,
  callback: () => {
    new Faze.Spoiler(document.querySelector('.js-spoiler'));
  },
});
```

HTML код:
```HTML
<div class="js-spoiler">
  <div class="title">Заголовок</div>
  <div class="body">
    Тело
  </div>
</div>
```

<a id="html-initialization"></a>
# Пример инициализации через HTML
```HTML
<div class="spoiler" data-faze="spoiler">
  <div class="title">Заголовок</div>
  <div class="body">
    Тело
  </div>
</div>
```