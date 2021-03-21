## 플라스크 어플리케이션 팩토리

#### 소스버전
- https://github.com/hidekuma/gogglekaap/compare/1.0.0...1.1.0

#### TODO
- [ ] 순환참조 장애
```python
import b

def print_ab():
    print('a: print_a')
    return b.print_b()

print_ab()
```
```python
import a

def print_b():
    print('b: print_b')

def print_c():
    print('b: print_c')
    return a.print_a()
)
```
- [ ] create_app 작성 및 이해 (팩토리 패턴)
- [ ] test.py로 확인해보기
- [ ] flask routes
- [ ] flask shell -> os.environ

----

### 레퍼런스
- https://flask.palletsprojects.com/en/1.1.x/patterns/appfactories/