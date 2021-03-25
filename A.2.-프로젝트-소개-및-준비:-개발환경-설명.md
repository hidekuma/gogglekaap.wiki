## 개발환경 설명

#### 장비
window사용자 분들은 세팅이 어려우시다면 [WSL2](https://ko.wikipedia.org/wiki/%EB%A6%AC%EB%88%85%EC%8A%A4%EC%9A%A9_%EC%9C%88%EB%8F%84%EC%9A%B0_%ED%95%98%EC%9C%84_%EC%8B%9C%EC%8A%A4%ED%85%9C) - ubuntu환경을 추천드립니다.
- mac OS

#### IDE
터미널 열어서 스크립트 실행하실 수 있는 환경이면 됩니다. 어떤 IDE든 상관없습니다. 가장 사용하기 편하신 툴을 사용하세요.
![image](https://user-images.githubusercontent.com/35549955/111417946-22f83480-872a-11eb-9a2d-aac3d5b3d6aa.png)

_<출처: [제트브레인](https://www.jetbrains.com/lp/python-developers-survey-2020)>_

----

### Python
python3.8에서만 사용가능한 소스들이 존재하므로, 꼭 버전을 맞춰주세요. (메이저 버전까지)
```bash
python -V                                                                                                                                           
Python 3.8.6
```


### Pyenv
python 버전 관리
```bash
pyenv versions                                                                                                                                       2.7.0
  system
  3.7.7
* 3.7.9 (set by /Users/hidekuma/.pyenv/version)
  3.8.6
```
- [mac](https://github.com/pyenv/pyenv)
- [window](https://github.com/pyenv-win/pyenv-win)

### Virtualenv
python 가상환경 관리
- [virtualenv](https://virtualenv.pypa.io/en/latest/installation.html)

### [virtualenvwrapper](https://virtualenvwrapper.readthedocs.io/en/latest/)
python 가상환경 관리 커맨드 툴
- [virtualenvwrapper](https://hidekuma.github.io/python/virtualenv/virtualenvwrapper/python-virtualenv-wrapper/)

----

### Docker
개발 및 프로덕션 디플로이 환경 구축
- version 20.10.5
  - [docker for mac](https://docs.docker.com/docker-for-mac/install/)
  - [docker for window](https://docs.docker.com/docker-for-windows/install/)

### docker-compose
도커 관리 툴
- [version 1.28.5](https://docs.docker.com/compose/install/)

----