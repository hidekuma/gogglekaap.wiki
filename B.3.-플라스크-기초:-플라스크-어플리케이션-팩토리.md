## 플라스크 어플리케이션 팩토리

#### 소스버전
- https://github.com/hidekuma/gogglekaap/compare/1.0.0...1.1.0

#### TODO
- [ ] [create_app 작성 및 이해](https://flask.palletsprojects.com/en/1.1.x/patterns/appfactories/)
  - FLASK_APP=gogglekaap/app.py:app flask run    
- [ ] 순환참조 장애
```python
import b

def print_a():
    print('a')
    b.print_b()

print_a()
```
```python
import a

def print_b():
    print('b')

def print_c():
    print('c')
    a.print_a()
```
- [ ] test.py로 확인해보기
- [ ] flask routes
- [ ] flask shell -> os.environ

----

### 레퍼런스
- https://flask.palletsprojects.com/en/1.1.x/patterns/appfactories/