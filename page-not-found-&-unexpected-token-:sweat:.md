### 문제점
- 처음 netlify를 통해 client를 배포하고 확인한 결과 메인화면은 정상적으로 표시됐지만, 새로고침을 하거나
- 주소창의 url을 수정해서 다른 페이지로 이동하려는 경우 `Page not found` 오류가 발생했다.
- [이 페이지](https://dev.to/rajeshroyal/page-not-found-error-on-netlify-reactjs-react-router-solved-43oa)에 따르면 client side routing을 하는 react-router와 달리 server side인 Netlify는 main 페이지가 아닌 non-root 페이지를 접근할 때 route를 정상적으로 처리하지 못한다고 한다.

### 해결방법
- _redirects 파일 사용하기
  - /* /index.html 200 
  - redirect to the root of your SPA URL
- [netlify.toml 파일 사용하기](https://docs.netlify.com/routing/redirects/#structured-configuration)
- 나는 netlify.toml 파일을 만들고 내용으로는 아래처럼 작성했다.
```
[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200
```
- 처음 netlify 를 통해 client 배포를 진행하는 대부분의 초심자들이 마주하는 오류인 것 같고, 이와 관련한 discussion도 많아서
- 굉장히 쉽게 해결책을 찾고 적용해서 성공하나 싶었는데...
- 아쉽게도 새로 배포한 링크를 확인해본 결과 Page Not Found 오류 대신
- `Uncaught SyntaxError: Unexpected token <` 라는 새로운 오류를 얻게 되었다. :sob: 
- index.html에서 뭔가 오타를 낸것도 아니고, netlify.toml 파일을 추가한 것 외에는 코드를 수정한 것도 없는데 SyntaxError가 발생했다고 하니
- 도무지 뭐가 문제인지 감이 안잡혔다. 추가적으로 webpack-dev-server를 통해 개발환경에서는 아무런 문제없이 동작하는 코드였다.
- 검색어도 여러번 바꾸고 오래동안 구글링을 했지만 좀 처럼 위의 오류에 대한 해결법을 찾을 수 없었다.
- 그러다가 다행히도 한 [블로그](http://lab.naminsik.com/4011)에서 해결책을 찾게되었다.
- 글쓴이 말에 따르면 index.html에서 번들링한 js파일을 불러오는 부분이 배포 전 번들링 파일을 임베드하고 있기 때문에 위와 같은 오류가 난다고 한다.
- (사실 이부분은 정확한 에러 원인을 모르겠다. 추가적인 공부가 필요하다.)
- 아무튼 글쓴이에 따르면 가장 기본적인 대응은 base href를 넣는 방법이라고 해서 `<base href="/" />`를 index.html에 추가했다.
- base 태그는 기준이 되는 base url/uri를 설정하여 사용할 수 있다고 한다.
- 이렇게 배포를 새로해보니 놀랍게도 새로고침 문제와 url을 직접수정하여 접근해도 오류없이 동작하게되었다.
- 열심히 만들고 배포도 못하나 싶었는데, 다행히 친절한 분이 올려준 해결책을 참고해서 배포를 마무리할 수 있었다.
- 당장의 문제는 해결했지만, 이해가 안가는 부분이 많아서 굉장히 찜찜했다...