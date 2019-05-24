**DOMManipulateLibrary (dml)**

`dml` это обертка над над нативным JS которая реализует не которые методы работы с DOM деревом и событиями страницы

***Page Events***

Библиотека реализует три события страницы `ready`, `load` и `resize`.

 * ****ready**** - обертка над `DOMContentLoaded` событием является аналогом `$(document).ready` из jQuery. 

   Пример использования:
   ```js
   dml.ready(function() {
     // do something
   });

   dml.ready(() => {
     // do something
   });
   ```

* ****load**** - обертка над `window.onload` является аналогом `$(window).load` из jQuery.
 Пример использования:
   ```js
   dml.load(function() {
     // do something
   });

   dml.load(() => {
     // do something
   });
   ```
 * ****resize**** - обертка над `resize` событием является аналогом `$(window).resize` из jQuery. 

   Пример использования:
   ```js
   dml.resize(function() {
     // do something
   });

   dml.resize(() => {
     // do something
   });
   ```
 * ****events**** - метод позволяющий повесить обработчик на несколько событий. 

   Пример использования:
   ```js
   dml.events('ready resize', function() {
     // do something
   });

   dml.events('ready resize', () => {
     // do something
   });
   ```



***DMLObject***

Для манипуляции DOM библиотека реализует метод `$`. Он создает объект обертку над `HTMLElement` или `NodeList`.

Пример использования:
   ```js
   // отобрать элементы с тегом footer 
   let footer = dml.$('footer');
   console.log(footer) // DomManipulateObject

   // обернуть созданный HTMLElement
   let elm = document.createElement('div'),
       elmObj = dml.$(test);
   ```

****DMLObject свойства****

Объект dml имеет 2 типа свойств. Служебные начинаются с `_`, они используются для внутренней работы библиотеки и рассмотрены здесь не будут. Второй тип публичные свойства, на данный момент таких два:

  * **is** - возвращает `true` если были найдены элементы соответствующие селектору и `false` в противном случае.

   Пример использования:
   ```js
   if(dml.$('#someId').is) doSomething();
   ```

* **node** - возвращает нативный `HTMLElement` или `NodeList`. Если вам требуется применить какие-то методы над нативными элементами, то обратится к ним можно так `dml.$('.someClass').node`.


 ****DMLObject методы****

Большинство методов возвращают `this` и их можно вызвать в цепочке. Ниже будут описаны методы которые присутствуют в библиотеке:

* **first** - метод вернет первый элемент если в свойстве `node` находится `NodeList` обернутый в библиотекой или сам себя если в `node` лежит `HTMLElement`.

Пример использования:

   ```js
   let first = dml.$('.someClass').first(); // DMLObject
   ```

* **addClass** - аналог `$('selector').addClass('someClass')` на `jQuery.

* **removeClass** - аналог `$('selector').removeClass('someClass')` на `jQuery.

* **toggleClass** - аналог `$('selector').toggleClass('someClass')` на `jQuery.

* **hasClass** - аналог `$('selector').hasClass('someClass')` на `jQuery.

* **show** - Меняет css свойство `display` принимает аргумент со значением свойства, по умолчанию `block`.

Пример использования:

   ```js
   dml.$('.someClass').show(); // set display: block
   dml.$('.someClass').show('flex'); // set display: flex
   ```
* **hide** - Меняет css свойство `display` на `none`.

* **toggleShow** - Меняет css свойство `display` принимает аргумент со значением свойства, по умолчанию `block`. Если у элемента `display` установлен в `none` то изменит его значение на значение аргумента, в противном случае на `none`

Пример использования:

   ```js
   dml.$('.someClass').toggleShow(); // set display: block or none
   dml.$('.someClass').toggleShow('flex'); // set display: flex or none
   ```
* **css** - добавляет inline style к элементу, в качестве параметра нужно передать объект.

Пример использования:

   ```js
   dml.$('.someClass').css({
      "background-color": "#000",
      "position": "fixed"
   });
   ```

* **attrGet** - Принимает два параметра `name` - имя атрибута и `fromNode` -  у каких элементов вытащить значение. Возвращает атрибута `name`. Если в `node` находится `HTMLElement` вернет значение его атрибута, если же там `NodeList` вернет массив значений.

 Пример использования:

   ```js
   dml.$('.someClass').attrGet('id'); // значение id если в node HTMLElement или id первого элемента NodeList
   dml.$('.someClass').attrGet('id', 'all'); // значение id если в node HTMLElement или массив id всех элементов NodeList
   dml.$('.someClass').attrGet('id', [1, 3, 5]); // значение id если в node HTMLElement или массив id 1, 3 и 5 элементов NodeList
   ```

* **attrSet** - Принимает два параметра `name` и `value`. Устанавливает значение `value` для атрибута `name`.


* **attrDel** - Принимает параметр `name`. Удаляет атрибут с именем `name`.


* **dataGet** - Обертка для `attrGet` но работает только с data атрибутами.

 Пример использования:

   ```js
   dml.$('.someClass').dataGet('id'); // значение data-id если в node HTMLElement или data-id первого элемента NodeList
   dml.$('.someClass').dataGet('id', 'all'); // значение data-id если в node HTMLElement или массив data-id всех элементов NodeList
   dml.$('.someClass').dataGet('id', [1, 3, 5]); // значение data-id если в node HTMLElement или массив data-id 1, 3 и 5 элементов NodeList
   ```

* **dataSet** - Обертка для `attrSet` но работает только с data атрибутами.

* **dataDel** - Обертка для `attrDel` но работает только с data атрибутами.

* **callHandler** - Метод позволяет задать функцию обработчик для всех элементов из `node`. Принимает параметр `handler` - функция обработчик, в которую передается каждый элемент из `node`. Т.е. если в node лежит `HTMLElement` то `handle` выполнится только для него,  если в `node` лежит `NodeList` тогда метод пробежит циклом по элементам из `NodeList` и для каждого из них выполнит `handler`

  Пример использования:

   ```js
   // для понимания работы метода запустите этот код))
   let elms = dml.$('.someClass');
   dl.log(elms);
   elms.callHanddler((elm) => {
      dl.log(elm)
   })
   ```

* **handleCheckMethod** - Метод работает так же как `callHandler` только `handler` является функцией проверкой, т.е. должен содержать проверку и возвращать `true` или `false`. Принимает второй параметр `behavior` указывает на поведение проверке если в `node` лежит `NodeList` "every" вернет `true` если handler для каждого элемента вернул `true` "some" если хотя бы для одного.
