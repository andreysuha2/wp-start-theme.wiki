В теме запрещено использовать `console.log` дабы логи разработчика не попадали в продакшин.
Вместо этого следует использовать библиотеку `dl` ее код находится в `src/assets/lib/js/devLogger.js` ее отличие от `console.log` в том что логи в консоль не будут падать в production окружении.

У библиотеки есть следующие методы:

* **log** - альтернатива `console.log`. Простой вывод чего либо в консоль.

```js
dl.log('Hellow world!');

let word = "Object",
    obj = {
        prop1: "test"
        prop2: "test2"
    }

dl.log(word, obj);

```

* **notify** - Логирование с меткой `notify`

* **warning** - Логирование с меткой `warning`

* **error** - Логирование с меткой `error`

* **handler** - метод позволяет выполнить какую-либо функцию только в `development` окружении.

```js
dl.handler(() => {
   doSomthingOnDev();
});
```

* **logInProduction** - если вам все же нужно вывести что-то в консоль в `poduction` окружении то можно использовать этот метод.

```js
dl.logInProduction("Run in "production" environment");
```

