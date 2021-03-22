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
![XPB1IiD048Rl-nG3NYmgUCv1fVQW1r6qBv2qMmYcIMqseeXGQpm84GzQq99AH0GF2a4g1lI9kfDtS98cDLN1x27iPlxlt_apAxPGsy9f6enfrW6W7s3G0VmOnbTFiHl2h8myEVZ4VaZd9LQp38FNX6wPDgnQrgxEMOlqUarlgQQ0LKFdfc3Sh1Ci8xg-V7K11r5yxH89PXgBoPhIxV3sFczFqJTuqseVihegL4srELJA4wpg](https://user-images.githubusercontent.com/35549955/111445444-c3605000-874e-11eb-921d-801cd50a7599.png)

세션은 서버에 저장되기 때문에, 트래픽이 몰리거나 사용 유저들이 많아지게 되면 그만큼 만들어야고 관리해야할 세션이 늘어납니다. 
<br/>이는 곧, 메모리 리크 장애로 이어집니다.

![SoWkIImgAStDuKehIinDLL1wlNdhcuuPR-REK7WpPy6R1Gsl9ozHKb1ECm11XMgklFoKL0NddCpKl193P8uHCiSOmb7IqzDJKaWiLaZ9Bob9JK5MuSTL2-46fnQLfHO1BKXB0WAkv9pyqXG5tzJS_A9Ak20Nr3u5NLqxg0Qea16ca36o4CHY1KnLVYXYN51NwEf2hRO2oXGNP-RdAVWf03sXy7hbbDUhLhnUjkRrjeOt2pSg](https://user-images.githubusercontent.com/35549955/111478307-4d221480-8773-11eb-9985-9804e73b9173.png)

따라서, 일반적으로는 아래와 같이 인프라를 구축합니다. 

![VL6zJiCm4Dxz5ATaGwIYwS264B0W0GiZOhZ4bpQIwqY9Yq08YI43EmmTMga3Jm12Ok2D4ju19x4ZKoAIwVkppzyT5WfpjPWBbkGu9_2gzu_wQLclbr2lDlNciNf-zS1FzfeVxXcJ6ISu5Yb9DNP1w8991xpHQEG15i0pfOWRihF03boqMYnIIKeozi3i37MvgjvAgDUVtozbjVxozCLjzfBo6yh7uAD8Ouh4Wbm-_CDl3J1W](https://user-images.githubusercontent.com/35549955/111477888-e69cf680-8772-11eb-8268-14267a749a72.png)

우리는 학습이 목적이므로, 서버 1대와 서버의 메모리 자원을 이용합니다.

- [ ] 크롬 개발자도구
- [ ] 암호화
----

