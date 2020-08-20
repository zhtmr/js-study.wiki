## Closure
* https://poiemaweb.com/js-closure
* https://koronya.github.io/javascript/2017/03/02/js-about-closure.html

### 1. 렉시컬 스코프
```
var x = 1;

function foo() {
  var x = 10;
  bar();
}

function bar() {
  console.log(x);
}

foo(); // ?
bar(); // ?
```
위 예제의 실행 결과는 함수 bar의 상위 스코프가 무엇인지에 따라 결정된다.   

- case 1. 함수가 호출되는 곳의 스코프를 따르는 경우  
-> bar의 상위 스코프는 foo와 전역이 된다. (bar()의 위치에 의해)  
- case 2. 함수가 선언된 곳의 스코프를 따르는 경우(렉시컬 스코프)  
-> bar의 상위 스코프는 전역이 된다.  

자바스크립트는 렉시컬 스코프를 따른다. 따라서 함수를 선언한 시점에 상위 스코프가 결정된다. 함수를 어디에서 호출하였는지는 스코프 결정에 아무런 의미를 주지 않는다.  

∴ 출력 결과 : 1, 1

### 2. var는 블록레벨 스코프를 따르지 않고 함수레벨 스코프를 따른다.
```
var funcs = [];

// 함수의 배열을 생성하는 for 루프의 i는 전역 변수다.
for (var i = 0; i < 3; i++) {
  funcs.push(function () { console.log(i); });
}

// 배열에서 함수를 꺼내어 호출한다.
for (var j = 0; j < 3; j++) {
  funcs[j]();
}
```
      
1. 함수 스코프 내에서 변수 i를 검색한다. 검색 실패
2. 상위 스코프(전역스코프)에서 i를 검색한다. 검색 성공(i=3)    
(위 코드 실행 결과 for문을 빠져나오면 후위연산에 의해 i=3이 된다.)    
3. i=3을 세번 배열에 저장한다.

∴ 출력 결과 : 3,3,3

```
var funcs = [];

// 함수의 배열을 생성하는 for 루프의 i는 전역 변수다.
for (var i = 0; i < 3; i++) {
  (function (index) { // index는 자유변수다.
    funcs.push(function () { console.log(index); });
  }(i));
}

// 배열에서 함수를 꺼내어 호출한다
for (var j = 0; j < 3; j++) {
  funcs[j]();
}
```
0,1,2 를 출력하기 위해선 스코프를 제한해야한다. 클로저를 이용해 
<hr/>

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