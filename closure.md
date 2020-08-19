## Closure
* https://poiemaweb.com/js-closure
* https://koronya.github.io/javascript/2017/03/02/js-about-closure.html
```
var name = 'global var';

function makeFnc() {
  var name = 'function var';
  function displayName() {
    console.log('name : ', name);
  }
  displayName()
}

makeFnc();
```
<hr/>

```
var name = 'global var';

function makeFnc() {
  var name = 'function var';
  function displayName() {
    console.log('name : ', name);
  }
  return displayName;
}

var myFnc = makeFnc();
console.log('myFnc : ', myFnc);

myFnc();
```
<hr/>

```
var myFnc3 = (function () {
  var name = 'function var3';
  function displayName() {
    console.log('name : ', name);
  }
  return displayName;
})();

myFnc3();
```