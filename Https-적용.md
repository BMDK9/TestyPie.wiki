# 🧇Https 적용
### 1. Https 도입 배경
* 보안성
* 검색의 우선 순위 상승
---
### 2. 적용 방식
***1. ACM + AWS Route 53 + AWS Load Balancer(채택)***   
2. Nginx + Certbot/SSL

* 채택 이유
  - 프로젝트의 최우선 고려사항은 `시간`
  - Nginx에 대한 학습 시간이 필요
  - 함께 사용하는 다른 AWS 서비스들과 쉽게 연동할 수 있다는 막연한 생각
    + S3, RDS, EC2