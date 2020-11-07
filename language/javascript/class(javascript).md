# Class  

>`ES6` 부터 생성된 `Class`는 다른 OOP와 같은 것 처럼 보이지만 내부는 전부 함수이자 Prototype으로 구현되어 있어 자바스크립트만의 독립적인 형식으로 생각해야 한다. 하지만 다른 OOP에서 넘어 올때 learning curve를 낮추기위해 제작된 만큼 사용에 있어서는 다른 OOP와 큰 차이점은 없음을 인지하고 시작하자  


### 정리 
| 기능 | ES5-Prototype | ES6-Class |
| ------ | ------ | ------|
| constructor를 함수로 실행 | O | X |
| superClass의 constructor, Method 호출 | X(기본). | O(super) |
| methods 상속 | O | O |
| static method 상속 | X(기본). | O |
| hoisting | O | O |
| TDZ(여기서 class는 let,const처럼 간주됨을 알 수 있다	 | X | O |
| 접근 제어자 | O | O(이기는 하나 only class 구현이 아니다) |


## 특징

#### 함수로 실행


```javascript
function ES5(name) {
  this.name = name;
  return name + ' es5';
}
class ES6 {
  constructor(name) {
    this.name = name;
    return name + ' es6';
  }
}
console.log(ES5('ES5'));                        // ES5 es5
console.log(ES5.prototype.constructor('ES5'));  // ES5 es5
console.log(ES6('ES6'));                        // Uncaught TypeError
console.log(ES6.prototype.constructor('ES6'));  // Uncaught TypeError
```

위의 코드에서 ES5는 new 키워드를 통해 객체를 생성할 수도 있고 전역 함수로서도 사용할 수 있는 반면  
ES6의 경우 Class를 이용하였기 떄문에 new 생성자 외의 방법으로는 사용할 수 없음을 알 수 있다  


#### super, extends

기존 prototype을 이용한 상속의 경우 자식의 생성자 함수가 부모의 생성자 함수를 덮어씌우는 방식으로 동작했기 때문에 부모의 생성자를 자식의 생성자에서 호출한 효과를 보기가 힘들었다  
(복잡한 방법을 통하여 가능은 하나 Parent의 인스턴스를 상속받아야 하기 때문에 prototype chain상에 실행 결과가 남게된다)  

**ES5 Prototype**
```javascript
function Parent() {
  this.a = 1;
}
function Child() {
  this.b = 2;
}
Child.prototype = new Parent();
Child.prototype.constructor = Child;
var obj = new Child();
console.log(obj.a, obj.b);              // 1 2
console.log(obj.hasOwnProperty('a'));   // false
console.log(obj.hasOwnProperty('b'));   // true
```
**ES6 Class**
```javascript
class Parent {
  constructor(){
    this.a = 1;
  }
}
class Child extends Parent {
  constructor(){
    super();
    this.b = 2;
  }
}
const obj = new Child();
console.log(obj.a, obj.b);              // 1 2
console.log(obj.hasOwnProperty('a'));   // true
console.log(obj.hasOwnProperty('b'));   // true
```

#### method 상속
**ES5**
```javascript
function Parent() { }
Parent.prototype.method = function() {
  return 'super';
}
function Child() { }
Child.prototype = new Parent();
Child.prototype.constructor = Child;
Child.prototype.method = function() {
  return Object.getPrototypeOf(this).method() + ' sub';
}
var obj = new Child();
console.log(obj.method());      // 'super sub sub'
```
**ES6 + this**
```javascript
class Parent {
  method() {
    return 'super';
  }
}
class Child extends Parent {
  method() {
    return Object.getPrototypeOf(this).method() + ' sub';
  }
}
var obj = new Child();
console.log(obj.method());      // 'super sub sub'
```
**ES6 class**
```javascript
class Parent {
  method() {
    return 'super';
  }
}
class Child extends Parent {
  method() {
    return super.method() + ' sub';
  }
}
var obj = new Child();
console.log(obj.method());      // 'super sub'
```
super키워드는 상위클래스만을 가르키기 떄문에 할 수 있는 현상  

#### static method  

**ES5**
```javascript  
function Parent() { }
Parent.staticMethod = function() {
  this.s = 11;
  return 'static';
}
Parent.prototype.method = function() {
  this.m = 12;
  return 'method';
}
function Child() { }
Child.prototype = new Parent();
Child.prototype.constructor = Child;
var obj = new Child();
```

**ES6**
```javascript
class Parent {
  static staticMethod() {
    this.s = 11;
    return 'static';
  }
  method() {
    this.m = 12;
    return 'method';
  }
}
class Child extends Parent { }
const obj = new Child();
```

**결과**
```javascript
console.log(obj.method());                   // 'method'
console.log(Child.prototype.method());       // 'method'
console.log(Parent.prototype.method());      // 'method'
// ES5
console.log(obj.staticMethod());             // Uncaught TypeError
console.log(Child.staticMethod());           // Uncaught TypeError
console.log(Parent.staticMethod());          // 'static'
// ES6
console.log(obj.staticMethod());             // Uncaught TypeError
console.log(Child.staticMethod());           // 'static'
console.log(Parent.staticMethod());          // 'static'
```



#### 접근제어자  

prototype에서와 같이 접근제어자가 없어서 사용자가 임의로 만들어 주어야 하는데 현재로서는  
`WeakMap`, `Symbol`, `_naming convention` 을 이용한 임시적인 해결책 밖에 존재하지 않는다  
완전히 private 된 것이 아닌 암묵적으로 private으로 간주하기로 한 것에 지나지 않는다  

constructor 내부에 인스턴스화 시켜서 생성하는 방법이 존재하는데 이 경우는 상속을 이용하기위한 Class의 본질적인 의미가 없어져버리는 방법이다  

결과적으로 class임에도 private을 사용하기 위해서는 앞서 사용하던 IIFE를 사용한 revealing module pattern을 사용하여야 한다

```javascript
const Person = (function() {
  
  let _name;

  const _hasName = function() {
    return 'not defined' === _name ? false : true; 
  }

  return class {

    constructor(name='not defined') {
      _name = name;
    }

    setName(name) {
      _name = name;
    }

    greet() {
      if (_hasName()) {
        console.log(`hi, I am ${_name}`);
      } else {
        console.log('this person has no name');
      }
    }

  }
})();

class Korean extends Person {

}

const American = (function() {

  return class extends Person {

  }
})();

const p3 = new Korean('Minsoo');
p3.greet();

const p4 = new American('Olive');
p4.greet();
```
