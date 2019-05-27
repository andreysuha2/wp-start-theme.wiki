Для ajax используется библиотека `http` ее код находится в `src/assets/lib/js/http.js`. Библиотека основана на библиотеке [axios](https://github.com/axios/axios). Все запросы отправляются на [siteurl]/wp-admin/admin-ajax.php, так что использовать библиотеку для вызова стороннего `api` не получится.

У библиотеки есть два метода с параметрами `action`, `data`, `options`.

**Методы**

* ***get*** - оправляет get запрос с указанными `action` и `data`.

* ***post*** - отправляет post запрос с указанными `action` и `data`

**Параметры**

* **action** - екшин к которому привязана функция на бекенде.

* **data** - объект с данными которые нужно отправить на бекенд. Обратите внимание внутри библиотека подмешивает action в data, по этому не следует использовать свойство `action` в корне объекта `data` так как он будет перезатерт.

* **options** - объект опций для axios. В большинстве случаев использование этого параметра вам не пригодится.

```js

// Пример get запроса на someAction
http.get('someAction', {
    "param1": "value1",
    "param2": "value2"
}).then((response) => {
   dl.log(response);
});

// Пример post запроса на someAction
http.post('someAction', {
    "param1": "value1",
    "param2": "value2"
}).then((response) => {
   dl.log(response);
});
```

**Сторонние api**

Для запроса на сторонние api можно использовать [fetch](https://learn.javascript.ru/fetch) из es6 или [axios](https://github.com/axios/axios).

```js
import axios from "axios";

// Пример запроса на сторонний api
axios.get("https://some-api.com", {
    params: {
       "param": "test-param"
    }
}).then((response) => {
    dl.log(response);
});

axios.post("https://some-api.com", {
    "param": "test-param"
}).then((response) => {
    dl.log(response);
});
```