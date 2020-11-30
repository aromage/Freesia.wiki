# history(frontend)

브라우저에서 제공해주는 세션 기록 인터페이스  

간단히 말하자면 방문기록에 대한 관리를 맡는다.  
브라우저의 뒤로가기, 앞으로가기 기능도 여기서 구현한다.

 * Attribute
   * length
   * scrollRestoration
   * state
 * method(all static)
   * back() == go(-1)
   * forward() == go(1)
   * go()
   * -pushState() 세션기록 스택에 추가. popstate이벤트 발생안함
   * -replaceState() 세션기록 스택 top 을 교체. popstate이벤트 발생안함

### popstate

세션 기록 관련 action으로 인하여 현재 활성화된 기록이 변경될 경우 발생하는 이벤트  

모든 브라우저에서 지원해주는 이벤트이지만, 슬프게도 firefox만 작동 시점이 다르다고한다... 다른 브라우저에서는 전부 페이지 로딩시에 이벤트가 발생한다


### 0-delay method

window 속성은 이미 상태가 변경 되었지만,
document 가 반영이 안된 시점일 수 있음 이를 위해서 브라우저 이벤트 루프의 끝에서 처리 수행하는 콜백함수를 사용하는 것이 용이

```
window.onpopstate = () => setTimeout (doSomeThing, 0);
```