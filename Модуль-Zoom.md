# Описание
Модуль Zoom позволяет просматривать увеличенное изображение исходной картинки в отдельном окне расположенного в указанной стороне от неё.

**Оглавление**

* [Пример инициализациии через JS](#js-initialization)
* [Пример инициализациии через HTML](#html-initialization)

<a id="js-initialization"></a>
# Пример инициализации через JS
JS код:
```javascript
Faze.add({
  pluginName: 'ZoomExample',
  condition: document.querySelectorAll('.image').length,
  callback: () => {
    new Faze.Zoom(document.querySelector('.image'), {
      size: 'right',
      width: 500,
      height: 500,
    });
  }
});
```

HTML код:
```HTML
<img class="image" src="https://via.placeholder.com/200x200" data-faze-full-image="https://via.placeholder.com/2000x2000">
```