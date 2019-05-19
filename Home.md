# Faze
Работа с фреймворком представляет собой создание так называемых плагинов(модулей) для модульного представления кодовой базы сайта.

Плагины могут исполнятся мгновенно после создания, если выполняется условие, например страница содержит нужный DOM элемент, либо содержать класс котороый инициализируется при вызове плагина из другого, посредством "**_plugins: [...]_**" и будет доступен через интерфейс _**plugins.ИМЯ_ПЛАГИНА.МЕТОД_ПЛАГИНА**_

## Пример создания простого плагина
```javascript
Faze.add({
  pluginName: 'TooltipTest',
  condition: document.querySelectorAll('.example').length,
  callback: () => {
    document.querySelectorAll('.example').forEach((exampleNode) => {
      exampleNode.addEventListener('click', () => {
        console.log('Работает!');
      });
    });
  },
});
```

## Пример создания и использования плагина-класса
```javascript
/**
 * Создаем плагин для использования
 */
Faze.add({
  pluginName: 'PluginExample',
  callback: () => {
    class PluginExample {
      constructor(name) {
        this.name = name;
      }

      sayHello() {
        console.log(`Привет ${this.name}!`);
      }
    }

    return PluginExample;
  },
});

/**
 * Используем ранее созданный плагин
 */
Faze.add({
  pluginName: 'PluginUseExample',
  plugins: ['PluginExample'],
  callback: (plugins) => {
    const pluginExample = new plugins.PluginExample('Максим');
    pluginExample.sayHello();
  },
});
```

## Доступные модули
[[Tooltip|Модуль Tooltip]]

[[Spoiler|Модуль Spoiler]]

[[Zoom|Модуль Zoom]]

[[Tab|Модуль Tab]]

[[Select|Модуль Select]]

[[Dropdown|Модуль Dropdown]]

[[Carousel|Модуль Carousel]]