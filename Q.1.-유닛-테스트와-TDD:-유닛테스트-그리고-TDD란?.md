## 유닛테스트 그리고 TDD란?
### 유닛테스트
IT 업계에서는 단위 테스트라고도 하며, 작성된 프로그램에서 소스 코드의 특정 모듈이 의도된 대로 정확히 작동하는지 검증하는 절차를 뜻합니다.
<br/>프로그램을 구성요소마다 작은 단위로 세분화하여, 제대로 프로그램이 작동하는지 테스트합니다.

### TDD
소프트웨어 개발 방법론 중의 하나이며, 테스트 주도 개발(test-driven development, TDD)의 약자입니다.
<br/>테스트 코드 작성이 주가 되는 개발 방법입니다.

---

### 빠르게 차이 이해하기
테스트 케이스 작성을 통해서, 높은 퀄리티의 코드생산을 보장하고 테스트를 자동화함으로써, 디버깅 시간을 단축하고 배포전에 버그를 예방한다는 점에서 두 개념의 목표는 동일합니다.
<br/>차이점은 **테스트 단계**가 개발 단계의 전 후, 어느쪽에 배치 되어있는지에 따라 나뉜다고 생각하면 이해가 편합니다.

#### 유닛테스트
![SoWkIImgAStDuIhEpimhI2nAp5KeBgdCIGMIHPd9O1ckLnlclDumHq7NJk5jQy-RhYLlktPmmLaWuTSRDhpjNyF5vP2QbmBK0G00](https://user-images.githubusercontent.com/35549955/111724610-de46d780-88a8-11eb-839d-2ea7be57472c.png)

개발을 진행하고, 개발된 프로그램을 검증하기위한 테스트 코드를 작성합니다.          

#### TDD
![SoWkIImgAStDuIhEpimhI2nAp5KeBgdCIGMIHPd9O1ckjwqzRxgMlEtQeQ1hf_1gmvpN6-OeS45fe8Z2wmqRtlQluU9oICrB0Me00000](https://user-images.githubusercontent.com/35549955/111724604-dd15aa80-88a8-11eb-957b-5099309c7db3.png)

개발을 진행하지 않았는데, 테스트 코드를 어떻게 작성할까요?
<br/>장애(fail)가 나는 테스트 코드를 작성하고, 테스트 코드를 통과(pass)하는 코드를 개발합니다.

##### 기본사이클
TDD에서는 아래와 같이 1~6을 반복하며, 코드를 작성해 나갑니다.
1. 작성하고자 하는 코드의 목표를 생각
2. 목표에 부합하는 테스트 코드를 작성
3. 2에서 작성한 코드를 실행하고 실패 노출
4. 테스트를 성공시키기 위한 코드를 작성
5. 테스트 코드를 성공 도출
6. 테스트 성공을 전제 조건으로 리팩토링

---

### 테스트를 통해 우리가 얻을 수 있는 것               
![fPBFIiD04CRl-nHZUxM1vjYAzbNIxBG6ucv8jg98GR2AY8TwY5HeIuJs7gLW3tsYP7q7iyccVq4FvhJCvlVDDzzEAn2MBteNBd6n8q1my9tkkG3g-6WBXpDYsOBxK4dYSHgFvNHOhu0L0FNgKEtwYApfEWmRcwFHvYvj7c2cnaoejjqU5jJwf26Ycbgiwo9eyE5PFitWXa3szGAqh](https://user-images.githubusercontent.com/35549955/111740710-8f109f00-88c8-11eb-8180-994d09e3a8cb.png)

_... a few moments later ...._

![fLBBJi905DtFLrpfUfhG9H3bLqhdKflKcQQT6erX9J54NR2fOG444zcZOSaNqU4VdAcbG3KcnbdTENVEEVSntKIwiKolGX9YNu8K40V-fGGMnEZ9G73YUbB4qDYkflbggkRZPWFS15ZK1CkF4Nax33Ys3g7T4o5hVwCv9Sq1gnUc-CMgef9aF5tkXmWbx-5PFRx17G5zqWGzDq5WU](https://user-images.githubusercontent.com/35549955/111741200-6e951480-88c9-11eb-9897-d70e9f14a203.png)

_... 전쟁의 서막 ..._

---- 

#### Python 테스트 툴
- unittest (https://docs.python.org/ko/3/library/unittest.html)
- pytest (https://docs.pytest.org/en/stable/)

----