## 프로젝트 소스 보는 법

#### 브랜치
- `main`: 미리 작성된 제공용 소스코드
- `newbie`: `0.0.0`버전 브랜치
- `lecture`: `0.0.0`버전을 시작으로 하는 강의용 브랜치
- `dev`: 강의 시뮬용(신경쓰시지 않으셔도 됩니다)

#### 소스 가져오기
```bash
git clone https://github.com/hidekuma/gogglekaap.git
```

#### 첫번째 강의소스로 같이 시작하기
```bash
git clone https://github.com/hidekuma/gogglekaap.git
git checkout newbie
git checkout -b {your branch name}
```
----

#### 버전관리
- `0.0.0` = github init
- `1.x.x` = 강의 소스 (기초)
- `2.x.x` = 강의 소스 (프로젝트)
- `3.x.x` = 이후 추가적으로 갱신되는 소스

#### 원격 저장소 태그에 변경점이 있을경우
```
git tag -d $(git tag) # 이미 pull해온 로컬 태그들을 전부 제거 후
git pull # 다시 pull 해온다
```

#### 특정버전으로 브랜치 강제 전환
변경점을 전부 초기화하므로, 사용에 주의
```bash
git clone https://github.com/hidekuma/gogglekaap.git
git reset --hard 0.0.0
rm -rf *
git restore .
```

----

#### 소스 버전 비교하기
<img src="https://user-images.githubusercontent.com/35549955/111403992-511d4a80-8711-11eb-894f-289d8992355d.gif" width="80%" height="auto"/>

##### 예시1) 현재 소스 상태(HEAD)엔 없고 1.x.x에 있는 소스
```bash
git diff HEAD..1.x.x
```
##### 예시2) 1.1.0엔 없고, 1.3.0 버전에 있는 소스
```bash
git diff 1.1.0..1.3.0
```

##### 예시3) 깃헙에서 보는법
- https://github.com/hidekuma/gogglekaap/compare/1.1.0...1.3.0

----

#### 의존성 패키지
requirements.txt 파일에 존재
```bash
pip freeze > requirements.txt # 설치된 소스 파일로 쓰기
pip install -f requirements.txt # 의존성 패키지 txt파일에 작성된 내용으로 설치하기
```

----

#### 데이터베이스
소스 버전에 따라 다르겠지만, 데이터베이스가 셋업되어야 정상동작하는 버전이 존재합니다. 이 경우 아래처럼 디비 업그레이드를 선진행이 필요합니다.
```bash
docker stop testdb
docker rm testdb
docker run --rm -d --name testdb \
-p 3306:3306 \
-e MYSQL_DATABASE=gogglekaap \
-e MYSQL_ROOT_PASSWORD=password \
mysql:5.7 \
--character-set-server=utf8 \
--collation-server=utf8_general_ci

flask db upgrade
```

----