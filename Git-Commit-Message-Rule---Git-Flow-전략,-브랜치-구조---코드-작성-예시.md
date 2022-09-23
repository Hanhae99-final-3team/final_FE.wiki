## **Git Commit Message Rule**

### **Format:  < type > commit message(최대한 자세하게, 한글로)**

- **feat** : 새로운 기능에 대한 커밋
- **fix** : 버그 수정에 대한 커밋
- **build** : 빌드 관련 파일 수정에 대한 커밋
- **chore** : 그 외 자잘한 수정에 대한 커밋
- **ci** : CI관련 설정 수정에 대한 커밋
- **cd** : CD관련 설정 수정에 대한 커밋
- **docs** : 문서 수정에 대한 커밋
- **style** : 코드 스타일 혹은 포맷 등에 관 한 커밋
- **refactor** : 코드 리팩토링에 대한 커밋
- **test** : 테스트 코드 수정에 대한 커밋


ex)
![깃_로그](https://user-images.githubusercontent.com/89531122/192068273-09c27c49-3358-4bb6-a4f6-fff8a92e2011.png)

[crystal993] <feat> 로그인 기능 개발

## Git-Flow 전략 / 브랜치 구조

- master: 라이브 서버에 제품으로 출시되는 브랜치.
- dev : 다음 출시 버전을 대비하여개발하는 브랜치.
- feat :추가 기능 개발 브랜치. develop 브랜치에 들어간다.
- hotfix: master 브랜치에서 발생한 버그를 수정하는 브랜치.
![깃flow](https://user-images.githubusercontent.com/89531122/192068288-78cc8ac7-e2a3-4574-8159-5ed5a67ba733.png)

## 참고 코드
### index.css

```css
@font-face {
  font-family: "Spoqa Han Sans Neo";
  font-weight: 300;
  src: local("Spoqa Han Sans Neo Light"),
    url("../src/styles/fonts/SpoqaHanSansNeo-Light.woff2") format("woff2"),
    url("../src/styles/fonts/SpoqaHanSansNeo-Light.woff") format("woff"),
    url("../src/styles/fonts/SpoqaHanSansNeo-Light.ttf") format("truetype");
  font-display: swap;
}
@font-face {
  font-family: "Spoqa Han Sans Neo";
  font-weight: 400;
  src: local("Spoqa Han Sans Regular"),
    url("../src/styles/fonts/SpoqaHanSansNeo-Regular.woff2") format("woff2"),
    url("../src/styles/fonts/SpoqaHanSansNeo-Regular.woff") format("woff"),
    url("../src/styles/fonts/SpoqaHanSansNeo-Regular.ttf") format("truetype");
  font-display: swap;
}
@font-face {
  font-family: "Spoqa Han Sans Neo";
  font-weight: 500;
  src: local("Spoqa Han Sans Medium"),
    url("../src/styles/fonts/SpoqaHanSansNeo-Medium.woff2") format("woff2"),
    url("../src/styles/fonts/SpoqaHanSansNeo-Medium.woff") format("woff"),
    url("../src/styles/fonts/SpoqaHanSansNeo-Medium.ttf") format("truetype");
  font-display: swap;
}
@font-face {
  font-family: "Spoqa Han Sans Neo";
  font-weight: 700;
  src: local("Spoqa Han Sans Bold"),
    url("../src/styles/fonts/SpoqaHanSansNeo-Bold.woff2") format("woff2"),
    url("../src/styles/fonts/SpoqaHanSansNeo-Bold.woff") format("woff"),
    url("../src/styles/fonts/SpoqaHanSansNeo-Bold.ttf") format("truetype");
  font-display: swap;
}
body {
  /* overflow-y, -webkit-overflow-scrolling 추가 */
  position: relative;
  overflow-x: hidden;
  overflow-y: auto;
  width: 100vw;
  height: 100vh;
  min-width: 250px;
  background-color: "#f5f6fa";
  margin: 0;
  font-family: "-apple-system", "BlinkMacSystemFont", "Segoe UI", "Roboto",
    "Oxygen", "Ubuntu", "Cantarell", "Fira Sans", "Droid Sans", "Helvetica Neue",
    sans-serif;
  -webkit-font-smoothing: antialiased;
  -webkit-overflow-scrolling: touch;
  -moz-osx-font-smoothing: grayscale;
  scroll-snap-type: none;
  scroll-behavior: smooth;
}

body::-webkit-scrollbar {
  display: none;
}

code {
  font-family: "Spoqa Han Sans Neo", "source-code-pro", "Menlo", "Monaco",
    "Consolas", "Courier New", monospace;
}

html {
  position: relative;
  overflow-x: hidden;
  font-size: 62.5%;
}

@media screen and (min-width:1024px) {
/* Desktop */
  html {
    position: relative;
    overflow-x: hidden;
    font-size: 91%;
  }
}
@media screen and (min-width:768px) and (max-width: 1023px) {
/* Tablet */
  html {
    position: relative;
    overflow-x: hidden;
    font-size: 85%;
  }
}
@media screen and (max-width:767px){
/* Mobile */
 html {
    position: relative;
    overflow-x: hidden;
    font-size: 80%;
  }
}
```

### reset.css

```css

* {
font-family: 'Noto Sans KR', sans-serif;
font-weight: 400;
line-height: 1.5;
font-size: 0.875rem;
margin: 0;
padding: 0;
box-sizing: border-box;
scroll-behavior: smooth;
}
div, ul li, ol li, p, span, strong, input, textarea {
color: var(--text-color);
}
// :: 배경색 설정
body {
background-color: var(--bg-color);
}
ul li, ol li {
list-style: none;
}
a {
text-decoration: none;
}
// :: 타이틀 폰트 설정
h3 {
font-size: 1.3125rem;
font-weight: 700;
color: var(--title-color);
margin-bottom: 0.5rem;
}
}
```