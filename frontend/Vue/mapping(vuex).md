

### store를 좀 멋있게 쓰자

[참고 자료](https://kdydesign.github.io/2019/04/06/vuejs-vuex-helper/)  
[Mapping이 작동하는 원리](https://itnext.io/mapping-for-vuex-beginners-43656ac41de9)

기본 맵핑 방법

```javascript
import {mapState, mapGetter} from 'vuex';

export default Vue.extend({
///...
computed: {
    ...mapState(['store에 저장된 state이름', '이름2']),
    //...mapState({ customName : 'store에 저장된 state이름'}) 

    ...mapGetter(['getter이름']),
},
///...
})
```

모듈에 있는 걸 매핑하고 싶을 경우

> `vuex - namespace`에 대해서 공부하고 오자

`Namespace`를 이용하여 접근 매핑 하는 경우 

```javascript
import {mapState} from 'vuex';

export default Vue.extend({
///...
computed: {
  ...mapState('module name(location)', {
    a: state => state.a,   //이렇게 할경우 모듈에 선언된 a를 this.a를 통하여 접근할 수 있다.
    b: state => state.b
  })
},
///...
})
```
아래 처럼 namespace지정 없이 직접 경로접근을 할 수도 있다
```javascript
computed: {
  ...mapState({
    a: state => state.some.nested.module.a,
    b: state => state.some.nested.module.b
  })
},
```



`Namespace`를 import시에 지정하는 방법도 있다. 
```javascript
import { createNamespacedHelpers } from 'vuex';
const { mapState } = createNamespacedHelpers('module name(location)'); //ex)detail, detail/data ...

export default Vue.extend({
///...
  computed: {
    ...mapState({
      a: state => state.a,
    }),
  },
///...
})
```



