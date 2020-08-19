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