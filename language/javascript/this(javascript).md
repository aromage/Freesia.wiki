### [Scope와 Context에 대하여][1]

[1]:http://ryanmorr.com/understanding-scope-and-context-in-javascript/

# this


자바스크립트에서 객체를 사용하게 되면 this의 이해가 불가피하다. this에 대해서 알고 가보자  
기본적으로 javascript 에서 this 는 함수가 실행되는 **주체** 를 얘기한다  

>이를 이해하기 위해서는 `함수(function)`와 `메소드(method)`의 차이에 대해서 알아야 하는데  
메소드는 `Object` 내부에 붙어있는 function을 뜻한다. new로 `Object`를 생성하게 되면 이 오브젝트 내부의 method에서 `this`는 해당 오브젝트 인스턴스를 가르키게 된다.  
반면 메소드가 아닌 함수의 경우 내부에서 this는 기본적으로 전역객체인 window를, **strict mode** 에서는 undefined가 되게 된다

```javascript
function Person(name, age) {
  this.name = name;
  this.age = age;
}

var soomin = new Person('soomin', 28);
console.log(soomin.name); // soomin
console.log(soomin.age);  // 28
```
위와 같이 생성자 (new)에서 사용하게 되면 생성된 객체의 멤버변수를 참조하게 된다. 하지만

```javascript
var seungmin = Person('seungmin', 28);

console.log(seungmin); // undefined
console.log(name);     // seungmin
console.log(age);      // 28
```
이렇게 사용할 경우 생성자가 아니기 때문에 그냥 함수인 Person 내부의 this는 전역객체가 되게 되고 name과 age가 전역변수가 되어 버린다.  

```javascript
this.x = 9; 
var module = {
  x: 81,
  getX: function() { return this.x; }
};

module.getX(); // 81

var getX = module.getX;
getX(); // 9, because in this case, "this" refers to the global object
```

이렇게 사용해도 this는 전역객체 window가 되는데, new Constructor로 인스턴스를 만든 뒤 인스턴스.method()를 호출하는 방식이 아니기 때문이다  


## Call, Apply

`Call`,`Apply` 를 통하여 특정함수를 실행할 때 `this`를 전역 객체에서 원하는 객체로 바인딩할 수 가 있다  
두 함수는 function 키워드 내부에 정의 되어 있는데 function.call 또는 function.apply를 통하여 사용할 수 있다

>`Call` 과 `Apply` 는 기본적으로 하는 기능이 똑같은데 `Call`은 인자를 **각각** `Apply`는 인자를 **배열**로 전달하는 차이가 있다  

  
```javascript
function Person(name) {  
    this.name = name || "혁준";
}

function Korean(name){  
    Person.apply(this, arguments);
    //Person.call(this, name);
}
```  
`Call` 과 `Apply`의 첫 번째 인자를 null로 정해주게 되면 자동적으로 this는 전역객체인 window를 참조하게 된다  

그리고 이 함수들을 이용하여 prototype 상속을 제어할 수 있다 


## Bind  

`Bind` 는 위의 `Call`,`Apply`와 다르게 객체를 인자로 넘겨서 실행시키는 것이 아니라 `this`가 인자로 넘어간 객체로 바인딩 된 새로운 함수를 리턴해준다
```javascript
var heeduk = {};
Person.bind(heeduk)('heeduk', 30); // 첫번째 괄호에서 리턴된 새로운 함수를 두번째 괄호쌍으로 실행

console.log(heeduk.name); // heeduk
console.log(heeduk.age);  // 30
```

`bind`를 통해 리턴된 함수는 따로 변수로 저장하여 새로운 객체를 생성하거나 하는데 사용할 수 있고,  

이를 통하여 바로가기 또한 만들 수 있다
```javascript
var unboundSlice = Array.prototype.slice;
var slice = Function.prototype.apply.bind(unboundSlice);

slice(arguments)
```



## 생성자 빌려쓰기  

```javascript
function Person(name) {  
    this.name = name || "혁준";
}

Person.prototype.getName = function(){  
    return this.name;
};

function Korean(name){  
    Person.apply(this, arguments);
}


//Korean.prototype = new Person(); -이렇게 써버리면 부모생성자가 두 번 호출됨


var kor1 = new Korean("지수");  
console.log(kor1.name);  // 지수  
console.log(kor1.getName()); //에러 없는 함수
```

위 코드를 보자 apply를 이용하여 Person생성자에 Korean을 통해 생성된 객체를 넘겨 생성자를 사용하였다  
이렇게 되면 Person의 생성자를 빌려쓴게 되는데,Korean 객체는 Person의 prototype을 Chain하지 않아 getName함수는 존재하지 않음을 알 수 있다. 즉, Person의 **this로 된 멤버들만 물려받게 되는 것을 의미**한다  

Person의 prototype 객체 또한 상속받고 싶다면 
```javascript 
Korean.prototype = Person.prototype;
``` 
를 추가하여 해결할 수 있다


여기까지가 기존 OOP를 했던 사람들이 알 수 있게 한 Classical한 방식의 상속이다





### 번외 : prototypal 한 방식의 재사용  

```javascript
var person = {  
    type : "인간",
    getType : function(){
        return this.type;
    },
    getName : function(){
        return this.name;
    }
};

var joon = Object.create(person);  
joon.name = "혁준";

joon.hasOwnProperty('getName'); //false
console.log(joon.getType());  // 인간  
console.log(joon.getName());  // 혁준  
```  

위 방식이 기존의 자바스크립트가 행하는 prototype방식의 상속이다 리터럴 방식으로 객체를 생성하고 이를 Object.create를 이용하여 객체를 생성 후 인자를 넘겨주는 방식이다  

**javascript에서는 이 상속 표현 방식을 가장 선호한다**