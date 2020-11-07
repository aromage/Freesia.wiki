# 프론트엔드 TDD(with Chai + Mocha)

## Testing

- **테스트 목표**
  - **단위테스트(UnitTest)**: 의미있는 코드 단위(묶음)이 적절히 기능을 수행할 수 있는지 확인
  - **통합테스트(IntegrationTest)**: 모듈간 호환성 문제를 위해 수행되는 테스트
  모듈간 인터페이스가 올바르게 작동하는지 테스트하게 됩니다
  - **E2E테스트(E2E)** : 유저스토리를 통하여 해당 어플리케이션이 원하는 대로 작동하는지에 대한 테스트

#### 소프트웨어에서의 Test

1. 테스트를 효과적으로 진행하기 위해, 코드로 테스트를 작성한다. 덕분에 이후 테스트를 자동화시킬 수 있다.

2. 테스트 케이스에는 입력 값(when), 실행 환경(given), 예상된 결과와의 비교(then) 등이 포함된다.

3. 예시
```javascript
// 개발 코드
function sum(a, b) {
  return a + b;
}

// 테스트 코드 (Jasmine)
describe('sum()', function() {
  it('두 인자의 합을 반환.', function() {
    expect(sum(3, 5)).toBe(8);
  });
});
```



## 우리가 사용할 프레임워크 = Mocha + chai

 * [`Mocha`](/tdd/mocha) : Testing Framework
 * [`Chai`](/tdd/chai) : Assertion Library    

  > Assertion  
  > 반드시 참(True)이여야 한다는 사항을 표현한 논리식

  > Assertion Library  
  > Assertion 논리식 표현을 위한 다양한 조건들을 지원해주는 라이브러리

  `Mocha`는 테스트 프레임워크지만 기본적인 **Assertion** 논리식을 지원하지 않기 때문에 `Chai` 나 `Should.js` 같은 **Assertion Library**를 가져와 사용하게 된다.

  `Chai`를 사용안할 경우
  ```javascript
  describe('sum()', function() {
    it('두 인자의 합을 반환.', function() {
      if(sum(3,5)===8){
        done();
      }
    });
  });
  ```
  `Chai`를 사용할 경우
  ```javascript
  describe('sum()', function() {
    it('두 인자의 합을 반환.', function() {
      assert(sum(3,5) === 8, 'sum function work correctly');
    });
  });
  ```


# Chai

> Assertion Library

이 라이브러리는 직접 사용해보면서 각 용어들을 익히는것이 중요하다

```javascript
//
var foo = 'bar'
  , beverages = { tea: [ 'chai', 'matcha', 'oolong' ] };
```


## 기본 Assert Style

```javascript
assert.typeOf(foo, 'string'); // without optional message
assert.typeOf(foo, 'string', 'foo is a string'); // with optional message
assert.equal(foo, 'bar', 'foo equal `bar`');
assert.lengthOf(foo, 3, 'foo`s value has a length of 3');
assert.lengthOf(beverages.tea, 3, 'beverages has 3 types of tea');
```


## BDD

기본적으로 `Chai`는 `Chaining`을 통해서 Assert 구문을 작성하게 된다
```javascript
expect(false).to.not.be.ok; //ok는 false, undefined, null이 아니면 통과한다.
```
추가적인 [`Chainable language`](https://www.chaijs.com/api/bdd/) 확인


#### expect

`chai`의 기본 assertion 구문입니다.

```javascript
//기본 비교
expect(foo).to.be.a('string');
expect(foo).to.equal('bar');
expect(foo).to.have.lengthOf(3);
expect(beverages).to.have.property('tea').with.lengthOf(3);
//중급 사용
expect(function () {}).to.not.throw();
expect({a: 1}).to.not.have.property('b');
expect([1, 2]).to.have.deep.members(2); //deep 은 '===' 를 대체한다. equals 는 '=='
expect([1, 2]).to.be.an('array').that.does.not.include(3); //include vs have ?? 무슨차이인가
```

```javascript
var answer = 43;

// AssertionError: expected 43 to equal 42.
expect(answer).to.equal(42);

// AssertionError: topic [answer]: expected 43 to equal 42.
expect(answer, 'topic [answer]').to.equal(42);
```


#### should

`expect`처럼 chain을 통한 assertion 구문이지만 각 object로 부터 chain이 시작됩니다  

```javascript
foo.should.be.a('string');
foo.should.equal('bar');
foo.should.have.lengthOf(3);
beverages.should.have.property('tea').with.lengthOf(3);
```


## expect vs should

chai공식 홈페이지 가이드에서는 아래와 같이 차이점을 설명합니다.

 * expect : 시작점이되는 `expect` 함수를 제공하기 때문에 모든 브라우저 및 `node.js`에서 작동합니다
 * should : `Object.prototype`을 확장하여 사용되기 때문에 `IE`에서 지원이 안됩니다. 

 > ??? 그럼 should의 장점은 무엇인가? 


 ## 1.Mocha

`Mocha` 기본 문법

```javascript
//app.js
export default function sayHello{
    return 'hello';
}
```

위의 자바스크립트 코드를 가져와 테스트용 파일 `app.spec.js`를 작성 후 테스트를 합니다
#### Testing
```javascript
import sayHello from '../app'

if (sayHello) {
  console.log('sayHello should return "hello"');
  if (sayHello() === 'hello') {
    console.log('Success');
  } else {
    console.log('Fail');
  }
}
```

기본적으로 테스팅은 이렇게 들어갑니다. 
`if` 로 확인하고 `console`로 메세지를 출력하는 것이 옛날 방식이였다면 이제 `Mocha`에서는
다음과 같이 테스트 코드를 작성합니다

#### Mocha style
```javascript
import sayHello from '../app'

describe('App test!', function () {
  it('sayHello should return hello', function (done) {
    if (sayHello() === 'hello') {
      done();
    }
  });
});
```

 위의 코드에서 `describe`는 테스트의 범위를 지정합니다.   
 `it()` 는 단위별 테스트를 설정합니다. 인자로는 테스트의 이름, 테스트 함수를 받습니다  
 `done()`을 통하여 테스팅이 성공하였는지 여부를 확인합니다


#### Assertion Code
```javascript
describe('App test!', function () {
  it('sayHello should return "hello"', function () {
    assert.equal(sayHello(), 'hello');
  });
});
```
위와 같이 `assert library`를 이용하여 테스팅 코드를 편하게 작성할 수 있습니다  


## 2.Vue의 적용
> 아래 코드에서는 Assertion Library 인 [`chai`](/tdd/chai) 의 `expect`문법이 적용 되어 있습니다

vue에서의 적용
```html
//TestComponent.vue
<template>
  <div>{{msg}}</div>
</template>

<script lang="ts">
import { Component, Prop, Vue } from 'vue-property-decorator';

@Component
export default class TestComponent extends Vue {
  @Prop() private msg!: string;
}
</script>
```
위와 같은 기본 컴포넌트가 있다. 기능이라고는 msg 프로퍼티를 출력하는 것 뿐
이를 테스트하기 위해서는 아래와 같이 작성할 수 있다.

```javascript
describe("TestComponent wrapper", () => {
  it("renders props.msg when passed", () => {
    const msg = "test code 1";
    const wrapper = shallowMount(TestComponent, {
      propsData: { msg }
    });
    expect(wrapper.text()).to.include(msg);
  });
});
```
1. `describe` 로 테스트 범위를 설정한다.
2. `it` 로 단위 테스팅을 설정한다.
3. 단위 테스팅 함수에 props로 넘길 인자를 설정한다(msg)
4. `shallowMount`를 통하여 테스팅할 컴포넌트를 렌더링한다. (이때 Props 전달)
5. `Assert` 코드를 이용하여 원하는 결과값인지 체크한다.  여기에서 사용된 Assert 코드인 `expect`에 대해서는 `chai`문서에서 확인하자



#### shallowMount vs mount

 * shallowMount : 하위 컴포넌트들을 전부 stub함. 유닛테스팅에서 사용
 * mount : 하위 컴포넌트를 전부 렌더링 함. 통합테스팅에서 사용



## 3.전처리와 후처리

`Mocha`에는 여러가지 전,후처리 `hook`이 정의 되어 있다.

 * before : `describe`시작시 실행된다. 
 * after : `describe` 가 끝날때 실행된다.
 * beforeEach : `it`가 시작되기 전에 실행된다
 * afterEach : `it`가 종료된 후 실행된다


`beforeEach` 와 `afterEach` 는 `describe`내에도 정의할 수 있는데 이 경우
각 `it`에 정의된 것 보다 먼저 실행 된다.


```javascript
describe("TestComponent shallowMount", () => {
  let wrapper: any
  const msg = "test code 1"
  before(() => {
    wrapper = shallowMount(TestComponent, {
      propsData: { msg }
    })
  })

  it("renders props.msg when passed", () => {
    expect(wrapper.text()).to.include(msg);
  })
})
```


## 4.비동기 테스트
`it()`의 콜백 인수로 done를 사용하면 자동으로 비동기 테스트를 인식하고, 비동기 로직이 완료 후 `done()`을 실행하면 테스트가 완료됩니다.

```javascript
describe('App test1', function () {
  it('async test', function (done) {
    doAsyncJob((data, err) =>{
        //error check
        if(err) {return done(err);}
        //work correctly
        done();
    })
  });
});
```

비동기 테스트는 done이 호출되지 않은채로 기본 2초가 경과하면 자동으로 테스트 실패가 됩니다.  
테스트를 진행할 때 -t, --timeout 옵션을 이용하거나, 단일 테스트 내 `this.timeout()`을 이용하여 제한 시간을 설정할 수 있습니다.


## 5.fetch 사용

```javascript
describe('Get star war movies', () => {
    it('should get 7', async () => {
        await fetch('http://swapi.co/api/films/')
            .then((res) => {
                return res.json()
            })
            .then((res) => {
                console.log(res);
                assert.equal(res.count, 7)
            })
    })
})
```

## 6.promise 사용

```javascript
describe('Example', function() {
  it('should invoke callback', function(done) {
    doPromiseJob()
      .then(function(data) {
        // assert data here
        done();
      })
      .catch(done);
  });
});
```

`Promise`의 경우 `Promise`객체를 반환함으로써 done없이 간단하게 테스팅을 작성할 수 있다.

```javascript
describe('Example', function() {
  before(function() {
    return doPromiseJob();
  });

  before(function() {
    return doPromiseJob()
      .then(function() {
        return doPromiseJob(); 
      });
  });
});
```

`Assertion library`에서 `should` 또는 `Promise`키워드를 제공해줄 경우 더 간단하게 사용할 수도 있다.

```javascript

describe('Example', function() {
  it('should invoke callback', function() {
    return doPromiseJob().should.eventually.equal("foo");
  });
});
```