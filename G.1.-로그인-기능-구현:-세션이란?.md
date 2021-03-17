## 세션이란?
세션을 이해하려면, HTTP와 Cookie에 대해 알아야합니다.

#### HTTP (Hyper Text Transfer Protocol)
우리가 평소 웹을 이용할 때, 자연스럽게 사용되는 **비연결성 프로토콜**입니다. 
<br/>단순히 요청(Request)이 오면, 그에 맞는 응답(Response)을 해주며, 여러가지 타입의 정보(HTML, JSON 등)를 주고받을 수 있는 녀석입니다.

![SoWkIImgAStDuU9opibCpIjHqBLJ24ujAaijKh1Iy0W92L08IYqiJIqkuOAA0kMXAk7onGNvUSMfN5mEgNafGAC0](https://user-images.githubusercontent.com/35549955/111439546-d53ef480-8748-11eb-9820-2c06b99f421d.png)


##### 비연결성 프로토콜이란?
연결 상태를 유지하지 않는 다는 뜻입니다. 예를 들면, 매 요청시 마다 로그인을 해야하는 상황이 발생합니다.
<br/>클라이언트가 어떤 상태인지 알 수 없기 때문입니다.

![SoWkIImgAStDuU9AogzGU3DdmPi53QysD2YyNZZdrVOTR-RkU3jrZiARviQtpNEu2e1ACvCp2nBpIXISSp9JyqguKlDIWFeWcbztjA3eL7WxhUDrrnI5Dyk1WaqpGCpNgrQyNhhZTVSI1UKq0n14CJCujQWijGXk9iGA1Lqxg8I2bO97I4Y0Gb1gOMbgSGaN5rGOg02g5AwWk20_h](https://user-images.githubusercontent.com/35549955/111440016-454d7a80-8749-11eb-99ce-e8ca26b88015.png)

이처럼 로그인과 같이 클라이언트의 **상태**를 유지하기 위해서 쿠키와 세션을 이용해야합니다.

----

#### Cookie & Session
HTTP프로토콜에서 상태를 유지하기 위해 쿠키와 세션이라는 방법이 존재합니다.

![XL9TIy9W5Bv_VyK1RvGAkjv5YNbH5v6aVy2FLnZfPZgbY41jNGH65ocep9X4u4N14AD1_YBVi__GsTpCfT1sCTwpvsFFinElQTcgLY-N6CkfLu26YMOJy7lcF4yStOAei3jYDCUXHVCOgn1OpikLhAB1aQfUo3myAibSqHXN2YJcA-g6cEg08zlfwgG4aUA-UuTuQLvjy6feTChBQ](https://user-images.githubusercontent.com/35549955/111442772-0b31a800-874c-11eb-940e-a34cd6b147e4.png)
