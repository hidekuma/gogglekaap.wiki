## AWS EC2 인스턴스 생성

#### TODO
- [ ] Ubuntu20 인스턴스 생성
- [ ] 보안그룹 생성
  - [ ] 80, 443 포트
  - [ ] 22 포트
- [ ] 키페어 저장
  - [ ] 권한 변경 (chmod400): 소유자 외의 사용자가 접근이 불가능하며 수정이 가능해서는 안 됩니다.
- [ ] ssh -i ~/.ssh/keypair.pem ubuntu@{ip}
  - [ ] 도커 설치
  - [ ] 도커컴포즈 설치
  - [ ] docker.sock 퍼미션

----

![ubuntu20](https://user-images.githubusercontent.com/35549955/114408206-2628f800-9be4-11eb-94ab-92b7071e2aad.png)


#### 도커 유저 퍼미션 변경
```bash
sudo groupadd docker
sudo usermod -aG docker ${USER}
sudo service docker restart
# ssh 재접속
ssh -i ~/.ssh/keypair.pem ubuntu@{ip}
```

#### 도커 버전 확인 커맨드
```bash
docker --version
docker-compose --versions
```

----

#### 레퍼런스
- https://docs.docker.com/engine/install/ubuntu/
- https://docs.docker.com/compose/install/

----