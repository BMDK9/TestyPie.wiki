# 🧇CI/CD Tool 결정
### 1. 도입 배경
* 휴먼에러 최소화
* 코드 통합의 자동화, 빠른 문제 발견
* 배포 자동화를 통한 리소스 절약

---
### 2. Jenkins vs GitHub Action
가장 많은 정보가 검색되는 두 가지를 비교  

> ### Jenkins

| 장점 | 단점 |
|:---:|:---:|
| 높은 수준의 확장성 & 자율성 | 많은 관리포인트 |
| 풍부한 레퍼런스 | 높은 진입장벽 |
|  | 사용을 위한 추가적인 서버 |

> ### GitHub Action
| 장점 | 단점 |
|:---:|:---:|
| 쉬운 사용 | Jenkins 대비 낮은 수준의 확장성 & 자율성 |
| 쉬운 Git 연동 | 통합이 제한된 몇몇 Tools |
| 별도의 설치 필요 없음 | 부족한 레퍼런스 |

### 3. GitHub Action 채택
1. 상황
* 최우선 고려 사항은 `시간`
  - 초심자들로 구성된 팀
  - CICD 구축 경험한 인원이 없음
  - 학습하지 않은 FE 구현이 필요한 상황

2. 채택 포인트
* `기회비용`에 집중
  - 프로젝트 완성이 우선되어야하는 상황에서 장점보다는 단점이 주된 고려 사항
  - 확장성과 자율성은 큰 문제가 되지 않음
  - 필요한 레퍼런스는 충분
  - 제한되는 Tool이 없음
  - 쉬운 난이도로 가장 중요한 자산인 `시간`을 아낄 수 있다고 판단


# 🧇CI 파이프라인
1. PR이 올라오면 프로젝트를 Build 하고, `SpringBoot` 내의 `TestCode` 실행
2. 1번 작업이 성공 시에만 Merge 될 수 있도록 함, `Git branch 보호 전략` 실행


# 🧇CD 파이프라인
### 1. 배경
* EC2 프리티어의 경우 메모리 이슈로 .jar 파일을 EC2 그대로 실행 시 서버 다운 될 가능성이 높다는 정보 습득
  - 프로젝트 초기 단계
    - 프로젝트의 용량이 더 커질 수 있다고 판단
    - 가능한 최적화 된 방법을 찾으려고 함

---
### 2. Docker vs S3 + AWS Code Deploy

> ### Docker
* EC2 내부 Docker 설치 후 해당 Docker로 Docker Image 다운 후 실행

> ### S3 + AWS code Deploy
* .jar파일, appspec.yml, deploy.sh를 zip파일로 압축 후 EC2 전송, 실행

---
### 3. Docker 채택
* zip파일로 보낸다면 용량 부족이라는 문제가 해결되지 않을 가능성이 큼
* S3를 사진 이미지 저장소로 사용하기로 설계
  - 설계에 어긋남

---
### 4. 결과
1. EC2 인스턴스 내부에 `Docker` 설치
2. 소스코드 `Docker Image Build` 하여 `DockerHub`에 업로드
3. EC2 인스턴스 내부의 Docker에서 2번에서 작성한 이미지를 다운로드(과정에 GitHub Actions `Secrets`에 작성한 `env파일` 읽음)
4. 다운로드한 이미지를 `컨테이너`로 실행

> ### GitHub Action Script 전문
```
name: Java CICD

on:
  push:
    branches: [ "main" ]
  pull_request:
    branches: [ "main" ]

permissions:
  contents: read

jobs:
  push_to_registry:
    name: Push to aws container registry
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v3

      - name: Set up JDK 17
        uses: actions/setup-java@v3
        with:
          java-version: '17'
          distribution: 'temurin'

      # gradle 캐싱
      - name: Gradle Caching
        uses: actions/cache@v3
        with:
          path: |
            ~/.gradle/caches
            ~/.gradle/wrapper
          key: ${{ runner.os }}-gradle-${{ hashFiles('**/*.gradle*', '**/gradle-wrapper.properties') }}
          restore-keys: |
            ${{ runner.os }}-gradle-

      #gradlew 권한 추가
      - name: Add permission
        run: chmod +x gradlew

      - name: make application-prod.properties
        if: contains(github.ref, 'develop') || contains(github.ref, 'main')
        run: |
          cd ./src/main/resources
          touch ./application-prod.properties
          echo "${{ secrets.PROPERTIES_PROD }}" > ./application-prod.properties
        shell: bash

      # gradle build
      - name: Build with Gradle
        env:
          SPRING_PROFILES_ACTIVE: prod
        run: ./gradlew clean build --stacktrace
        shell: bash

      #도커 빌드 & 이미지 push
      - name: Docker build & push to prod
        if: contains(github.ref, 'develop') || contains(github.ref, 'main')
        run: |
          docker login -u ${{ secrets.DOCKER_ID }} -p ${{ secrets.DOCKER_PASSWORD }}
          docker build -t testy-pie -f ./Dockerfile .
          docker tag testy-pie:latest ${{ secrets.DOCKER_ID }}/testy-pie:latest
          docker push ${{ secrets.DOCKER_ID }}/testy-pie:latest

  pull_from_registry:
    name: Connect server ssh and pull from container registry
    needs: push_to_registry
    runs-on: ubuntu-latest
    steps:
      #docker 이미지를 ec2 서버에 다운 실행
      - name: Deploy to prod
        if: contains(github.ref, 'develop') || contains(github.ref, 'main')
        uses: appleboy/ssh-action@master
        with:
          host: ${{ secrets.EC2_HOST_NAME }}
          username: ${{ secrets.EC2_USER_NAME }}
          key: ${{ secrets.EC2_PRIVATE_KEY }}
          port: ${{ secrets.EC2_PORT }}
          script: |
            docker pull ${{ secrets.DOCKER_ID }}/testy-pie:latest
            docker stop testy-pie
            docker rm testy-pie
            docker run -d --name testy-pie -p 8080:8080 ${{ secrets.DOCKER_ID }}/testy-pie
            if docker images -f "dangling=true" -q | grep . > /dev/null; then
              docker rmi $(docker images -f "dangling=true" -q)
            fi
```