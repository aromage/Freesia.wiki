# 개요

>자바스크립트 에서는 공식적으로 Private 과 Public이 정의되어 있지 않다  
하지만 약간의 디자인패턴을 이용하여 객체 내부에 Private function 과 Public Function 을 구현할 수 있다

# 사전지식  

### IIFE(Immediately Invoked Function Expression)  

즉시 실행 함수표현식 이라고 하는 이 기법은 함수를 생성과 동시에 즉시 실행하고자 할 때 사용한다

아래의 코드를 보자
```javascript 
var greet = function(){
      return 'Hello';
}();
```
함수 끝에 있는 괄호쌍이 함수를 즉시 실행시키는 것을 뜻한다

또한, Javascript에서는 기본적으로 함수 표현식을 변수에 할당하지 않으면 Syntax parser로 부터 에러가 발생하게 되는데 이를 익명함수 전체를 괄호쌍으로 감쌈으로써 해결할 수 있다

```javascript
(function () {
    'use strict';
    // Code goes here...
})();
```
위와 같이 괄호쌍으로 익명의 함수를 감싸면 `Syntax Error` 없이 끝에 `()`을 입력함으로써 즉시 실행시킬 수 있다    
>즉시실행을 위한 괄호쌍의 경우 익명함수를 감싸는 괄호쌍 안에 있어도 상관은 없지만, 표현은 통일하는 것이 좋다
  

### Revealing module pattern(노출식 모듈 패턴)
모듈 내의 노출된 메소드만 명시적으로 지정하는 디자인 패턴

```javascript
var myModule = (function(window, undefined) {
  function myMethod() {
    console.log('myMethod');
  }

  function myOtherMethod() {
    console.log('myOtherMethod');
  }

  return {
    someMethod: myMethod,
    someOtherMethod: myOtherMethod
  };
})(window);

myModule.myMethod(); // Uncaught TypeError: myModule.myMethod is not a function
myModule.myOtherMethod(); // Uncaught TypeError: myModule.myOtherMethod is not a function
myModule.someMethod(); // console.log('myMethod');
myModule.someOtherMethod(); // console.log('myOtherMethod');
```

이와 같이 IIFE를 이용하여 함수를 즉시 실행 시킨 후 노출 하고 싶은 메소드만을 지정하여 return 시키면 변수 내에는 노출된 메소드만 가진 Object가 되어 내부 함수를 접근제어 시킬 수 있다  

위의 코드를 풀어 쓰면 이런 방식이 된다
```javascript
var myModule = (function(window, undefined){
    
  var publicAPI = {};

  var myMethod = function() {
    console.log('myMethod');
  }

  var myOtherMethod = function() {
    console.log('myOtherMethod');
  }
  
  publicAPI.someMethod = function(){
    myMethod();
    //Code goes here
  }
  
  publicAPI.someOtherMethod = function(){
    myOtherMethod();
  }
  
  return publicAPI;
})(window);

myModule.myMethod(); // Uncaught TypeError: myModule.myMethod is not a function
myModule.myOtherMethod(); // Uncaught TypeError: myModule.myOtherMethod is not a function
myModule.someMethod(); // console.log('myMethod');
myModule.someOtherMethod(); // console.log('myOtherMethod');
```

이 패턴을 통해서 Javascript에서는 Global에 새로운 변수나 함수를 등록할 때 제3의 스크립트가 등록한 변수나 함수와 있을지 모를 **충돌을 피하거나 최소화**할 수 있게 된다  

ECMA6 에서는 class 와 module 이 추가됨으로써 좀더 명시적으로 사용할 수 있지만 이전 버전에서는 이 디자인 패턴을 이용하여 명시적으로 노출할 메소드나 변수만 지정하여 global에 노출하게 된다  


### 생성자 패턴과의 결합

위의 사전지식을 통하여 Private / Public function 을 구현할 수 있으며 생성자와 IIFE를 통하여 Initialize또한 할 수 있다  

```javascript
var MyPlugin = (function () {
	'use strict';
         // Create the Constructor object
	var Constructor = function () {

		var publicAPIs = {};

		// A private method
		var somePrivateMethod = function () {
			// Code goes here...
		};

		// A public method
		publicAPIs.doSomething = function () {
			somePrivateMethod();
			// Code goes here...
		};

		// Return the Public APIs
		return publicAPIs;
	};

        // private method
        anotherPrivate = function(){}        

	// Return the Constructor
	return Constructor;
})();
```


### 번외 : javascript 의 `Singleton`  


```javascript
var MyPlugin = (function () {
	'use strict';
        let instance;
         // Create the Constructor object
	function MyPlugin() {
            if(!instance){
		
                var publicAPIs = {};

		// A private method
		var somePrivateMethod = function () {
			// Code goes here...
		};

		// A public method
		publicAPIs.doSomething = function () {
			console.log(this); // 생성자 함수가 this가 됨
			// Code goes here...
		};
		// Return the Public APIs
		instance = publicAPIs;
            }
            return instance;
	};

        // private method
        doPrivateSomething = function(){}

        // public method - MyPlugin 은 현재 생성된 생성자 함수를 뜻함
        MyPlugin.prototype.doMoreSomethind  = function(){}

	// Return the Constructor
	return MyPlugin;
})();
```
