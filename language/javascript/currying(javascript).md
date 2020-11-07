[커링 기초][1]

[1]:https://sujinlee.me/currying-in-functional-javascript/  


## 1.개요

>n개의 인자를 받는 함수를 n개의 함수로 나눠 받음으로써 부분적으로 적용된 함수를 체인으로 계속 생성해 나가는 것.  

설명만보면 이해가 쉽지 않으니 다음 예제를 보자  
```javascript
var greet = function(greeting, name) {
  console.log(greeting + ", " + name);
};
greet("Hello", "Heidi"); //"Hello, Heidi"
```
이 함수는 두 개의 인자를 받는다. 이 두 인자를 함수 두개로 나눠보자
```javascript
var greetCurried = function(greeting) {
  return function(name) {
    console.log(greeting + ", " + name);
  };
};
var greetHello = greetCurried("Hello");
greetHello("Heidi"); //"Hello, Heidi"
greetHello("Eddie"); //"Hello, Eddie"
```
이렇게 사용하여 함수 인자 하나에 대하여 독립시킨 함수를 생성할 수 있게 된다.   

이를 반복하면 N개의 인자에 대하여 N개의 함수를 생성함으로 써 반복적으로 사용되는 인자에 대해 독립성을 가지는 함수들을 생성할 수 있게 된다.  

**하지만 남용할 경우 구문이 복잡해진다**  
>남용사례
```javascript
var greetDeeplyCurried = function(greeting) {
  return function(separator) {
    return function(emphasis) {
      return function(name) {
        console.log(greeting + separator + name + emphasis);
      };
    };
  };
};
```

이런 남용사례를 피하기위해
함수명과 함수의 인자만 가지고 각 변수마다 분할하여 Currying을 해주는 makeCurrying 함수를 만들어 쓸 수 있다.
```javascript
var curryIt = function(uncurried) {
  //아래 prototype.slice.call은 object인 arguments를 array로 변환해주는 함수인데 이는 추후 자세히 다룬다
  var parameters = Array.prototype.slice.call(arguments, 1);
  return function() {
    return uncurried.apply(this, parameters.concat(
      Array.prototype.slice.call(arguments, 0)
    ));
  };
};
```
`uncurried`에 함수 이름과 그 뒤에 `Parameter`들을 전부 넘겨주게 된다면 각각 Slice하여

```javascript
var greeter = function(greeting, separator, emphasis, name) {
  console.log(greeting + separator + name + emphasis);
};
var greetHello = curryIt(greeter, "Hello", ", ", ".");
greetHello("Heidi"); //"Hello, Heidi."
greetHello("Eddie"); //"Hello, Eddie."

var greetGoodbye = curryIt(greeter, "Goodbye", ", ");
greetGoodbye(".", "Joe"); //"Goodbye, Joe."
```

이런 방식으로 덜 복잡한 구문으로 함수를 Currying할 수 있게 된다

>Currying 에서는 **인자 순서**가 매우 중요하다. 인자가 앞으로 올 수록 변동가능성이 적고 뒤에 있을 수록 변동가능성이 높기 때문이다
