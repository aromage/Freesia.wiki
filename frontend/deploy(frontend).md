
1. [D2 CommonJS and AMD][1]  
2. [AMD][2]  
3. [CommonJS][3]    
4. [ES6 module][4]  
5. [Module All][5]  
6. [UMD][6]  
7. [UMD Example][7]  
8. [NPM publish][8]   

[4]:https://blueshw.github.io/2017/05/16/ES-require-vs-import/
[1]:https://d2.naver.com/helloworld/12864
[2]:https://d2.naver.com/helloworld/591319
[3]:https://www.daleseo.com/js-module-require/
[5]:https://velog.io/@doondoony/JavaScript-Module-System
[6]:https://sub0709.blogspot.com/2019/04/javascript-umd.html
[7]:https://github.com/umdjs/umd
[8]:https://heropy.blog/2019/01/31/node-js-npm-module-publish/


### NPM 모듈 배포 실습 정리

`npm install soomin`으로 현재 배포되어있는 모듈을 설치할 수 있습니다  
[npm publish][1]로 npm에 모듈 배포하는 법에 대하여  
[npm publish 고려사항][2]  

[1]:https://heropy.blog/2019/01/31/node-js-npm-module-publish/
[2]:https://ui.toast.com/weekly-pick/ko_20170818/


#### npm publish setting file  

```javascript
{
  "name": "soomin",  //이 이름을 통해 npm module 이 export됩니다
  "version": "0.1.1", // publish마다 버전을 올려주어야 합니다
  "description": "practice for javascript UMD and npm distribution",
  "main": "dist/soomin.js", //target js 경로
  "directories": {
    "example": "examples",
    "lib": "lib"
  },
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1" 
      //module을 cli로 제어할 수 있는 코드를 작성하는 곳
  },
  "repository": {
    "type": "git",
    "url": "http://10.217.66.21/sw_architecture_tf/javascript-study.git"
  },
  "author": "soomin",
  "license": "MIT", //라이센스
  "engines": {
    "node": ">=0.10.3 <0.12", 
    "npm" : "~1.0.20"
  }
}
```

#### sourcecode
```javascript
(function(global, factory){
    (typeof define === 'function' && define.amd) ? define(factory) : //amd 환경
    (typeof exports === 'object') ? modules.exports = factory() : //commonJS환경
    global.soomin = factory(); //global import

}(this, function(){ //실제 배포하고 싶은 기능
    'use strict';
    return {
        hello:function(def){
            console.log("this is UMD!" + def);
        }
    };
}));


```
 
코드는 UMD로 작성되어 각각 사용하고자 하는 환경에 맞춰 Export됩니다  


  
ES6 import 환경의 경우  
`import test from 'soomin';`  하여 사용할 수 있습니다  

Global환경에서 적용하고 싶을 경우
`<script src = "soomin.js의 location"></script>`  
형식으로 사용할 수 있습니다



### Webpack 빌드와 UMD

위에서는 UMD패턴을 직접 작성하였지만
Webpack을 이용하여

```javascript
//./webpack.config.js
module.exports = {
    ...
    output: {
        library: ['soomin', 'hello'],
        libraryTarget: 'umd'
    }
    ...
};
```
로 빌드를 진행할 경우 알아서 webpack이 모듈들을 UMD로 감싸줍니다
원하는 namespace 를 형성하여 umd형태로 export할 수 있습니다
빌드 후 dist에 존재하는 js 코드를 npm으로 배포하면 됩니다