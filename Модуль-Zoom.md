# Описание
Модуль Zoom позволяет просматривать увеличенное изображение исходной картинки в отдельном окне расположенного в указанной стороне от неё.

**Оглавление**

* [Пример инициализациии через JS](#js-initialization)
  * [Параметры инициализации](#js-initialization-params)
* [Пример инициализациии через HTML](#html-initialization)
  * [Параметры инициализации](#html-initialization-params)
* [Доступные функции](#methods)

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

<a id="js-initialization-params"></a>
## Параметры инициализации
### image
**Описание:** путь к картинке оригинального размера

**Тип:** string

**По умолчанию:** undefined

### side
**Описание:** сторона с которой должно появится окно с увеличенной картиной

**Тип:** string, может содержать только значения - _'top', 'right', 'bottom', 'left'_

**По умолчанию:** 'right'

### width
**Описание:** ширина окна с увеличенной картинкой в пикселях

**Тип:** number

**По умолчанию:** 300

### height
**Описание:** высота окна с увеличенной картинкой в пикселях

**Тип:** number

**По умолчанию:** 300

<a id="html-initialization"></a>
# Пример инициализации через HTML
```HTML
<img data-faze="zoom" class="image" src="https://via.placeholder.com/200x200" data-faze-full-image="https://via.placeholder.com/2000x2000">
```

<a id="html-initialization-params"></a>
## Параметры инициализации
### data-faze-zoom-image
**Описание:** путь к картинке оригинального размера

**По умолчанию:** undefined

### data-faze-zoom-size
**Описание:** сторона с которой должно появится окно с увеличенной картиной

**По умолчанию:** 'right'

### data-faze-zoom-width
**Описание:** ширина окна с увеличенной картинкой в пикселях

**По умолчанию:** 300

### data-faze-zoom-height
**Описание:** высота окна с увеличенной картинкой в пикселях

**По умолчанию:** 300

<a id="methods"></a>
# Доступные функции
### setImage(source: string): void
**Описание:** обновление картинки для приближения