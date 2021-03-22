## 플라스크 매크로와 폼에 MDL 디자인 적용

#### 소스버전
- https://github.com/hidekuma/gogglekaap/compare/1.15.1...1.16.0
  - 프런트 코드 제공 및 로그인 폼에 디자인 입히기
- https://github.com/hidekuma/gogglekaap/compare/1.16.0...1.16.1
  - _error.html에 디자인 적용
  - 매크로 작성 및 적용

#### TODO
- [ ] MDL 라이센스 삽입 (https://github.com/google/material-design-lite/blob/mdl-1.x/LICENSE)
- [ ] CSS 코드 제공 (https://raw.githubusercontent.com/hidekuma/gogglekaap/main/gogglekaap/static/css/style.css)
- [ ] CSSVars 적용
```
<!--CSS Vars JS-->
<script src="https://cdn.jsdelivr.net/npm/css-vars-ponyfill@2"></script>

# style.js
/*CSS*/
cssVars({});
```
- [ ] 회원가입, 로그인 페이지 MDL 디자인 적용
- [ ] _mdlforms를 통해 MDL 폼 필드 작성 자동화하기
- [ ] _error.html에 디자인 적용

----