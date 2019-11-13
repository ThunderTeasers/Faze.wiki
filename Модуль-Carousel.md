# Описание
Карусель в текущем варианте имеет две анимации изменения слайдов, а именно:
* slide - где следующий слайд плавно сдвигает текущий в указанном направлении
* fade  - где текущий слайд плавно исчезает, а на его месте плавно появляется следующий

Так же, карусель имеет элементы управления, а именно:
* пагинация  - точки которые сигнализируют какой слайд активен, так же есть возможность нажать на точку и перейти на слайд
* стрелки    - стрелки переключения слайдов вперед/назад
* счетчик    - счетчик слайдов, показывает текущий слайд и сколько слайдов всего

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
  pluginName: 'CarouselExample',
  condition: document.querySelectorAll('.carousel-product').length,
  callback: () => {
    new Faze.Carousel(document.querySelector('.carousel-product'), {
      autoplay: true,
      pages: true,
      counter: true,
    });
  }
});
```

HTML код:
```HTML
<div class="carousel-product">
  <img src="https://via.placeholder.com/350x150">
  <img src="https://via.placeholder.com/350x150">
  <img src="https://via.placeholder.com/350x150">
  <img src="https://via.placeholder.com/350x150">
</div>
```

<a id="js-initialization-params"></a>
## Параметры инициализации
### autoplay
**Описание:** флаг автовоспроизведения карусели.

**Тип:** bool

**По умолчанию:** false

### counter
**Описание:** отображать ли счетчик слайдов.

**Тип:** bool

**По умолчанию:** false

### pages
**Описание:** отображать ли пагинацию слайдов.

**Тип:** bool

**По умолчанию:** false

### arrows
**Описание:** отображать ли стрелки переключения.

**Тип:** bool

**По умолчанию:** true

### duration
**Описание:** время смены слайдов, в мс.

**Тип:** number

**По умолчанию:** 3000

### infinite
**Описание:** является ли прокрутка карусели бесконечной, если нет, то соответствующие стрелки будут автоматически деактивироватся на первом и последнем слайде

**Тип:** bool

**По умолчанию:** true

### useSlideFullSize
**Описание:** учитывать ли при измерении размера слайда его "margin".

**Тип:** bool

**По умолчанию:** false

### stopOnHover
**Описание:** флаг остановки ли при наведении.

**Тип:** bool

**По умолчанию:** false

### animation -> type
**Описание:** тип анимации, может быть: '_slide_', '_fade_'.

**Тип:** string

**По умолчанию:** 'fade'

### animation -> time
**Описание:** длительность анимации в миллисекундах.

**Тип:** number

**По умолчанию:** 1000

### animation -> direction
**Описание:** направление смены слайдов, может быть: '_vertical_', '_horizontal_'. Используется только для анимации 'slide'.

**Тип:** string

**По умолчанию:** 'horizontal'

### callbacks -> created
**Описание:** пользовательская функция, исполняющаяся при создании

**Аргументы:** _CallbackData_

**По умолчанию:** undefined

### callbacks -> changed
**Описание:** пользовательская функция, исполняющаяся при выборе другой опции

**Аргументы:** _CallbackData_

**По умолчанию:** undefined

## CallbackData

### holderNode
**Описание:** DOM элемент содержащий слайды.

**Тип:** HTMLElement

### carouselNode
**Описание:** DOM элемент в котором находится всё, что относится карусели.

**Тип:** HTMLElement

### slidesNodes
**Описание:** DOM элементы слайдов.

**Тип:** HTMLElement[]

### controlsNode
**Описание:** DOM элемент родителя всех управляющих элементов карусели.

**Тип:** HTMLElement | null

### pagesNode
**Описание:** DOM элемент пагинации слайдов.

**Тип:** HTMLElement | null

### arrowsNode
**Описание:** DOM элемент родителя стрелок.

**Тип:** HTMLElement | null

### arrowsNodes
**Описание:** DOM элементы стрелок, не путать с _arrowsNode_.

**Тип:** HTMLElement | null

### counterNode
**Описание:** DOM элемент счетчика слайдов.

**Тип:** HTMLElement | null

### totalSlides
**Описание:** общее число слайдов.

**Тип:** number

### index
**Описание:** индекс активного слайда.

**Тип:** number

### currentSlideNode
**Описание:** DOM элемент активного слайда.

**Тип:** HTMLElement | null

<a id="html-initialization"></a>
# Пример инициализации через HTML

HTML код:
```HTML
<div class="carousel-product" data-faze="carousel">
  <img src="https://via.placeholder.com/350x150">
  <img src="https://via.placeholder.com/350x150">
  <img src="https://via.placeholder.com/350x150">
  <img src="https://via.placeholder.com/350x150">
</div>
```

<a id="html-initialization-params"></a>
## Параметры инициализации
### data-faze-carousel-autoplay
**Описание:** флаг автовоспроизведения карусели.

**По умолчанию:** 'false'

### data-faze-carousel-counter
**Описание:** отображать ли счетчик слайдов.

**По умолчанию:** 'false'

### data-faze-carousel-pages
**Описание:** отображать ли пагинацию слайдов.

**По умолчанию:** 'false'

### data-faze-carousel-arrows
**Описание:** отображать ли стрелки переключения.

**По умолчанию:** 'false'

### data-faze-carousel-duration
**Описание:** время смены слайдов, в мс.

**По умолчанию:** '3000'

### data-faze-carousel-infinite
**Описание:** является ли прокрутка карусели бесконечной, если нет, то соответствующие стрелки будут автоматически деактивироватся на первом и последнем слайде

**По умолчанию:** 'true'

### data-faze-carousel-use-slide-full-size
**Описание:** учитывать ли при измерении размера слайда его "_margin_".

**По умолчанию:** 'false'

### data-faze-carousel-stop-on-hover
**Описание:** флаг остановки ли при наведении.

**По умолчанию:** 'false'

### data-faze-carousel-animation-type
**Описание:** тип анимации, может быть: '_slide_', '_fade_'.

**По умолчанию:** 'fade'

### data-faze-carousel-animation-time
**Описание:** длительность анимации в миллисекундах.

**По умолчанию:** '1000'

### data-faze-carousel-animation-direction
**Описание:** направление смены слайдов, может быть: '_vertical_', '_horizontal_'. Используется только для анимации '_slide_'.

**По умолчанию:** 'horizontal'