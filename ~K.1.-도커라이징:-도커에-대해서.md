## 도커에 대해서
애플리케이션을 신속하게 구축, 테스트 배포할 수 있는 소프트웨어 플랫폼

기초 프로젝트에서 만들었던 mysql을 떠올려볼까요?
- [데이터베이스 로컬 개발환경 구축](https://github.com/hidekuma/gogglekaap/wiki/H.1.-%EB%8D%B0%EC%9D%B4%ED%84%B0%EB%B2%A0%EC%9D%B4%EC%8A%A4:-%EB%8D%B0%EC%9D%B4%ED%84%B0%EB%B2%A0%EC%9D%B4%EC%8A%A4-%EB%A1%9C%EC%BB%AC-%EA%B0%9C%EB%B0%9C%ED%99%98%EA%B2%BD-%EA%B5%AC%EC%B6%95)



#### 도커 컨테이너와 VM
도커 이미지를 통해
VM, 컨테이너 = 서로 다른 환경
VM 은 하드웨어 가상화
OS 자원을 이용하고, 격리된 환경에서 프로세스 실행


VM

가상 하드웨어 위에 OS부터 띄움

컨테이너
호스트 OS위에 Docker데몬을 이용하여 Container를 띄움


이미지
- 특정 컨테이너를 실행시키기 위한 환경 및 집합체

