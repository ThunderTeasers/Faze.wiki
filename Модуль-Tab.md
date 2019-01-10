# Описание
Модуль табов представляет из себя набор "заголовков" связанных с набором "тел" через data атрибут. Одновременно может отображаться только одно "тело", какое именно отображается, зависит от того, на какой "заголовок" нажали. 

По умолчанию отображается первый.

**Оглавление**

* [Пример инициализациии через JS](#js-initialization)
  * [Параметры инициализации](#js-initialization-params)
* [Пример инициализациии через HTML](#html-initialization)

<a id="js-initialization"></a>
# Пример инициализации через JS
JS код:
```javascript
Faze.add({
  pluginName: 'TabsExample',
  condition: document.querySelectorAll('.faze-tabs').length,
  callback: () => {
    new Faze.Tab(document.querySelector('.faze-tabs'));
  }
});
```

HTML код:
```HTML
<div class="faze-tabs">
  <div class="faze-tabs-headers">
    <div class="faze-tab-header" data-faze-tab-body="1">Таб 1</div>
    <div class="faze-tab-header" data-faze-tab-body="2">Таб 2</div>
  </div>
  <div class="faze-tabs-bodies">
    <div class="faze-tab-body" data-faze-tab-body="1">Тело 1</div>
    <div class="faze-tab-body" data-faze-tab-body="2">Тело 2</div>
  </div>
</div>
```

<a id="js-initialization-params"></a>
## Параметры инициализации
### selectors - headers
**Описание:** CSS селекторы заголовков табов

**Тип:** string

**По умолчанию:** '.faze-tabs-headers .faze-tab-header'

### selectors - bodies
**Описание:** CSS селекторы тел табов

**Тип:** string

**По умолчанию:** '.faze-tabs-bodies .faze-tab-body'

<a id="html-initialization"></a>
# Пример инициализации через HTML
```HTML
<div class="faze-tabs" data-faze="tab">
  <div class="faze-tabs-headers">
    <div class="faze-tab-header" data-faze-tab-body="1">Таб 1</div>
    <div class="faze-tab-header" data-faze-tab-body="2">Таб 2</div>
  </div>
  <div class="faze-tabs-bodies">
    <div class="faze-tab-body" data-faze-tab-body="1">Тело 1</div>
    <div class="faze-tab-body" data-faze-tab-body="2">Тело 2</div>
  </div>
</div>
```