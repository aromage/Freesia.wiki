### Prototype 이란? 

Javascript 에서는 기본 데이터 타입을 제외한 모든 것이 객체인데, 객체가 만들어지기 위해서 자신을 만드는데 사용된 원형 프로토타입 객체를 이용하여 생성되게 된다. 이 때 만들어진 객체 안에 __proto__ 속성이 자신을 만들어낸 원형을 의미하는 프로토타입 객체를 참조하는 숨겨진 링크가 존재하는데 이 링크를 **Prototype**이라고 정의한다. 


### 객체의 Prototype과 상속 예시
> [MDN docs][1]  
> Prototype을 이용하여 Javascript는 해당 객체(함수)에 생성자를 부여할 수 있다    
> 자바스크립트에서 생성자는 함수를 new로 호출하기만 하면 된다  
> ECMA2015에서 class 키워드가 도입 되었으나 여전히 js 는 javascript 기반이다  
> 어떤 객체를 생성하게 될 경우 그 객체는 자동으로 같은 이름의 Prototype을 가지게 된다 이를 이용하여 상속을 구현할 수 있다  
```javascript
function Car() {};
Car.prototype.handle = 1;
Car.prototype.wheel = 4;
var bmw = new Car();  //그냥 객체 생성

var audi = function() {}; 
audi.prototype = Car.prototype; //prototype chain
audi.prototype.type = 'manual';

var a4 = new audi();
console.log(a4.wheel); // => 4 출력
console.log(a4.type); // => 'manual' 출력

var bmw2 = new bmw(); // 에러 - constructor가 아님 즉 class 개념으로 보면 function 이 class가 된다
``` 

위 코드를 통하여 new를 이용하면 각 객체의 원형을 기반으로 새로운 객체가 만들어짐을 알 수 있고, 이 prototype을 chain하여 만든 함수또한 부모 환경을 가지고 있는 새로운 prototype을 보유하여 새로운 객체를 만듬을 알 수 있다


### Prototype 을 통한 함수 추가 방법들 
```javascript
function car(){};
//프로토타입 정의
car.prototype = {
  addproperty : function(v){ console.log(v); }
}

//함수를 추가 - 이 추가 방법이 프로토타입 정의 보다 위에있으면 무시당한다 
car.prototype.go = function(){
  console.log('gogogo');
}

var bmw = new car();

bmw.go(); //gogogo
bmw.addproperty('gogo'); // gogo
```
----

> javascript에서 `var test = {};` 를 쓰면 Object를 만들게 된 것인데 프로토타입 관점에서 보면 Object type의  
프로토타입을 상속받은 객체라고 볼 수 있다  
> 사실 기존 OOP 언어들과 같은 용어를 쓰기 위해 상속이라고 표현을 한 것이지 실제로는 리스트 처럼 객체(함수)들이 연결 되어 있는 것이고 클래스보다 훨씬 동적이다  



 
 [1]:https://developer.mozilla.org/ko/docs/Web/JavaScript/Guide/Inheritance_and_the_prototype_chain