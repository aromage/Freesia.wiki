### 1.클로저와 스코프(Scope)

클로저에 들어가기 전에 있어서 Scope에 대해서 조금 더 알아보자  
>함수는 서로의 Scope에 접근할 수 없다

```javascript
function first () {
  const firstFunctionVariable = 'I’m part of first'
}
function second () {
  first()
  console.log(firstFunctionVariable) // Error, firstFunctionVariable is not defined
}
```
누구나 다 아는 사실이다
하지만, Javascript에서 함수 내부에 함수가 선언될 경우 내부의 함수는 외부 함수에 접근할 수 있다  
이를 `nested scope` 라고 한다.  
```javascript
function outerFunction () {
  const outer = 'I’m the outer function!'
    
  function innerFunction() {
     const inner = 'I’m the inner function!'
     console.log(outer) // I’m the outer function!
  }
    
  console.log(inner) // Error, inner is not defined
}
```





### 2.기본

MDN 에서 Javascript 의 Closure는 이렇게 정의 되어 있다.
> 함수와 함수가 선언된 어휘적 환경의 조합  
  
아래 예시를 보자
```javascript
function makeAdder(x) {
  var y = 1;
  return function(z) {
    y = 100;
    return x + y + z;
  };
}

var add5 = makeAdder(5);
var add10 = makeAdder(10);
//클로저에 x와 y의 환경이 저장됨

console.log(add5(2));  // 107 (x:5 + y:100 + z:2)
console.log(add10(2)); // 112 (x:10 + y:100 + z:2)
//함수 실행 시 클로저에 저장된 x, y값에 접근하여 값을 계산
```

이 예제를 통해 리턴된 함수가 클로저를 형성하여 x의 값(환경)을 저장하고 있음을 알 수 있다

여기서 makeAdder(x)가 여러 환경의 함수를 찍어낼 수 있는 공장같음을 인지하고 있어야 한다

일반적으로 웹은 Event Driven 형식의 구조를 가지고 있기 때문에 하나의 메소드(이벤트)를 가지는 객체(버튼 등)에 대하여
클로저는 유용하게 쓰일 수 있다  

또한, 환경을 저장하는 특징으로 인하여 함수형언어의 기능 중 하나인 [Currying][2] 을 구현할 수 있다.

[2]:./Currying

### 3.목적

함수 내부에 함수를 선언했다면 기본적인 Closure는 생성되었다고 보면 되는데 이를 쓰는 목적은  
> 1. Side Effect 제어
> 2. Private 변수 생성

크게 두가지로 볼 수 있다

1. **side Effect** 제어의 경우 javascript 가 비동기 방식의 프로그래밍을 지향하기 때문에 생기는데 이는 다음에 알아보도록 하자
기본적으로 함수를 호출 후 **원하는** 순간에 동작하게 하기 위해서 클로져를 사용하게 된다.

2. 클로져는 외부 함수의 변수에 접근할 수 있지만. 다른 함수들은 클로져 외부함수의 변수에 접근할 수 없기 때문에 클로져를 getter/setter로서 활용하여 private 변수로서 동작하게 만들 수 있다. 


### 4.반복문과 클로져

순차적으로 이벤트를 등록할 때 반복문과 클로져를 이용하여 등록하게 되는데 이 때 

```javascript
 var arr = [];
 for (var i=0; i<5; i++){
      arr[i] = function(){
           return i;
      }
 }
```
이런 방식으로 등록하게 되면 `arr[0] = 5`를 출력하게 된다
`var i` 라는 변수가 함수스코프로 for문 밖에 호이스팅(선언)되었기 때문이다
클로저는 자신 내부에 `i` 라는 변수가 없기 때문에 Scope Chain으로 상위 `i`를 찾게 되는데 이 때 클로저의 실행시점이 반복문이  
끝난 시점이기 때문에 `arr[0]~arr[4]`의 함수는 전부 5를 return하게 된다

이를 해결하기 위해서

```javascript
var arr = [];
for (var i=0; i<5; i++){
     arr[i] = function(id){
          return function(){
               return id;
          }
     }(i);
}
```
이런 방식으로 반복문내부에서 `i`를 인자로받는 즉시 실행함수를 만들어 처리하는 법과
```javascript
 var arr = [];
 for (let i=0; i<5; i++){
      arr[i] = function(){
           return i;
      }
 }
```
`i`변수를 `let`으로 선언하여 `i`가 호이스팅 되지 않게하여 클로저가 내부 상태에서만 참조도록 하게 한다   

최근 이런 현상들 때문에 ES6에서 `let`/`const`의 블록체인 스코프가 제공된 이후로는  
**ES6 Javascript** 코드에서 `var`는 거의 안쓴다고 한다.