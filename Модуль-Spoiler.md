# Описание
Спойлер представляет из себя заголовок и тело, тело раскрывается и закрывается при нажатии на заголовок.

<a id="js-initialization"></a>
# Пример инициализации через JS
JS код:
```javascript
Faze.add({
  pluginName: 'SpoilerExample',
  condition: document.querySelectorAll('.spoiler').length,
  callback: () => {
    new Faze.Spoiler(document.querySelector('.spoiler'));
  }
});
```

HTML код:
```HTML
<div class="spoiler">
  <div class="title">Заголовок</div>
  <div class="body">
    Тело
  </div>
</div>
```