## 플라스크 매크로와 폼에 MDL 디자인 적용
#### 수업 진행 후, 버그 발견 및 수정
- [링크 - static/_mdlforms.html](hhttps://github.com/hidekuma/gogglekaap/wiki/O.1.-%EA%B8%B0%EC%B4%88-%EB%A7%88%EB%AC%B4%EB%A6%AC-:-%EC%A0%95%EB%A6%AC)

---

#### 소스버전
- https://github.com/hidekuma/gogglekaap/compare/1.15.1...1.16.1
----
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

<script charset="utf-8">
 cssVars({});
</script>
```
- [ ] 회원가입, 로그인 페이지 MDL 디자인 적용
 - login.html
```
{% extends "/layout.html" %}

{% block title -%}
    Login
{%- endblock %}

{% block body -%}
    <div class="mdl-grid">
        {% include "_errors.html" %}
        <div class="mdl-cell mdl-cell--4-col"></div>
        <div class="mdl-cell mdl-cell--4-col">
            <div class="mdl-card-wide mdl-card mdl-shadow--2dp">
                <form method="POST" action="{{ url_for('auth.login') }}">
                    {{ form.csrf_token }}
                    <div class="mdl-card__title">
                        <div id="logo">
                            <span class="material-icons">
                                article
                            </span>
                        </div>
                        <span id="logoTitle" class="mdl-card__title-text">
                            <a href="/">Kaap</a>: Login
                        </span>
                    </div>
                    <div class="mdl-card__supporting-text">
                        <!--TODO: Macro 만들기-->
                        {{ form.user_id.label }} {{ form.user_id(minlength=4, maxlength=20) }}
                        {{ form.password.label }} {{ form.password(maxlength=20) }}
                    </div>

                    <div class="mdl-card__actions mdl-card--border">
                        <div class="mdl-grid">
                            <button class="mdl-cell mdl-cell--12-col mdl-button mdl-button--raised mdl-button--colored mdl-js-button mdl-js-ripple-effect mdl-color-text--white">
                                Login
                            </button>
                        </div>

                        <div class="mdl-grid">
                            <div class="mdl-cell mdl-cell--12-col">
                                <a href="{{ url_for('auth.register') }}">회원가입</a>
                                <a href="{{ url_for('base.index') }}" style="float: right">홈</a>
                            </div>
                        </div>
                    </div>
                </form>
            </div>
        </div>
        <div class="mdl-cell mdl-cell--4-col"></div>
    </div>
{%- endblock %}
```
  - register.html
```
{% extends "/layout.html" %}

{% block title -%}
    Register
{%- endblock %}

{% block body -%}
    <div class="mdl-grid">
        {% include "_errors.html" %}
        <div class="mdl-cell mdl-cell--4-col"></div>
        <div class="mdl-cell mdl-cell--4-col">
            <form method="POST" action="{{ url_for('auth.register') }}">
                {{ form.csrf_token }}
                <div class="mdl-card-wide mdl-card mdl-shadow--2dp">
                    <div class="mdl-card__title">
                        <a href="javascript:window:history.back();" class="mdl-button mdl-js-button mdl-js-ripple-effect mdl-button--icon">
                            <i class="material-icons">arrow_back</i>
                        </a>
                        <div id="logo">
                            <span class="material-icons">
                                article
                            </span>
                        </div>
                        <span id="logoTitle" class="mdl-card__title-text">
                            <a href="/">Kaap</a>: Sign Up
                        </span>
                    </div>
                    <div class="mdl-card__supporting-text">
                        <!--TODO: Macro 만들기-->
                        {{ form.user_id.label }} {{ form.user_id(minlength=4, maxlength=20) }}
                        {{ form.user_name.label }} {{ form.user_name(minlength=4, maxlength=20) }}
                        {{ form.password.label }} {{ form.password(maxlength=20) }}
                        {{ form.repassword.label }} {{ form.repassword(maxlength=20) }}
                    </div>

                    <div class="mdl-card__actions mdl-card--border">
                        <div class="mdl-grid">
                            <button class="mdl-cell mdl-cell--12-col mdl-button mdl-button--raised mdl-button--colored mdl-js-button mdl-js-ripple-effect mdl-color-text--white">
                                Sign up
                            </button>
                        </div>
                    </div>
                </div>
            </form>
        </div>
        <div class="mdl-cell mdl-cell--4-col"></div>
    </div>

{%- endblock %}
```
- [ ] _error.html에 디자인 적용
```
<div class="mdl-cell mdl-cell--4-col"></div>
<div id="errors" class="mdl-cell mdl-cell--4-col">
  <ul class="mdl-list">
    {%- for message in get_flashed_messages() -%}
      <li class="mdl-list__item">
        <span class="mdl-list__item-primary-content">
          <i class="material-icons mdl-list__item-icon">info</i>
          {{ message }}
        </span>
      </li>
    {%- endfor -%}
  </ul>
</div>
<div class="mdl-cell mdl-cell--4-col"></div>
```
- [ ] _mdlforms를 통해 MDL 폼 필드 작성 자동화하기 (from import, macro)
  - width 100%
- [ ] indent filter
```
{% filter indent(width=8) -%}
{% include "_errors.html" %}
{%- endfilter %}
```
- [ ] indent
```
{{ render_text_field() | indent(24) }}
```
- [ ] auto complete off

----

#### 레퍼런스
- https://getmdl.io/components/index.html#lists-section
- https://getmdl.io/components/index.html#cards-section
- https://getmdl.io/components/index.html#layout-section/grid

----