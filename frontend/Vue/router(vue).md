# router(vue)

### router
본래 라우터란 어떤 네트워크 안에서 통신 데이터를 보낼 경로를 선택하는 과정이라고 정의한다.  
기본적으로 웹 라우팅이란 어떤 주소에 대해서 서버가 어떤 응답을 보내야 하는지 매칭하는 것으로 이해했는데, 원래 전통적인 방법인 SSR에서는 각 url마다 서버가 응답할 페이지를 돌려주는 방식으로 프론트에서 라우팅을 할 필요가 없었다.  
이는 웹페이지에 SPA가 도입되면서 프론트엔드에서도 라우팅기능이 필요하게 되었고, 최근 SPA를 구성하는 프론트엔드 프레임워크들은 공식적이든 비공식적이든 라우터 라이브러리가 존재한다.

### Vue router

Vue에선 기본적으로 제공해주는 router 기능이 있다.  
기능을 한 마디로 정리하자면 다음과 같다
 > 특정 경로에 컴포넌트를 출력 해준다

출력 될 컴포넌트는 특정 컴포넌트의 `<router-view>` 태그에 렌더링이 된다.

```javascript
//router/index.js
import Vue from 'vue';
import VueRouter from 'vue-router';
Vue.use(VueRouter);

const router = new VueRouter({
  mode: "history",
  routes: [
    { path: "/", component: Index },
    { path: "*", component: NotFount },
  ],
}) 

//main.js
new Vue({
  el: "#app",
  render: h => h(App),

  // 라우터 객체를 넘겨준다
  router,        
})
```

### Mode(Hash, History)
위에 라우터 선언시 mode parameter가 보일 것이다.  
default값은 `hash`이다.

`hash`모드일 경우 기본적인 url은 다음과 같다
```
http://myurl.com/#/{myroutingaddress}
```
> 궁금한 사항 : 위 hash모드는 URL hash를 이용해서 full URL을 시뮬레이팅 하기 때문에 페이지가 새로고침이 안된다고 한다. 정확히 무슨의미?

`history`모드로 변경되면 다음과 같이 바뀐다
```
http://myurl.com/{myroutingaddress}
```
> history mode는 history.pushState를 이용하여 페이지가 리로딩 되지 않게 한다    
hash 와의 가장 큰 차이점은 서버에서 서비스 할 경우, SPA이기 때문에 `index.html` 파일 하나만 존재하여, root url외의 경로에서 404 에러가 발생한다는 점이다.  
그렇기 때문에 서버에 하위 경로에 대하여 다시 index.html redirection을 해야 하며, 이렇게 설정한 경우 404오류없이 어떠한 url에서도 index로 돌아가기 때문에 404 경로또한 추가해 주어야 한다.

> 여기서 궁금증. hash는 어떤 방식이기 때문에 서버 설정 없이도 spa에서 url mapping을 해주는건가...


### router-link
간단하게 말하면 vue에서 사용하는 `<a>`태그이다  
하지만 다음과 같은 이유로 `<router-link>`사용을 적극 권장한다고 한다.
 * history mode와 hash mode에서 똑같이 동작한다.
 * 새로고침(갱신) 없이 화면 전환이 가능하다.
 * base option에도 같은 방식으로 동작한다.(첫 번째 항목과 같음)

### Vue.$route
현재 활성화된 Route값. Read Only속성이다.  
보통 query/param값에 접근을 위해 쓰인다. 

### Vue.$router
라우터 객체  
보통 라우터 static method에 접근하기 위해 많이 쓰인다.



### [[Window.history|history(frontend)]]



### `<router-view :key="$route.fullPath">`




