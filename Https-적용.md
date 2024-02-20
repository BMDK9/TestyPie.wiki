# 🧇Https 적용
### 1. 도입 배경
* 보안성
* 향상된 검색 우선 순위(SEO)
---
### 2. 적용 방식
***1. ACM + AWS Route 53 + AWS Load Balancer(채택)***   
2. Nginx + Certbot/SSL

* 채택 이유
  - 최우선 고려 사항은 `시간`
    + 초심자들로 구성된 팀
    + CICD 구축 경험한 인원이 없음
    + 학습하지 않은 FE 구현이 필요한 상황
  - Nginx와 Reverse Proxy에 대한 학습 시간이 필요
  - ACM의 편의성
    + SSL/TLS 인증서와 키를 만들고 저장하고 갱신하는 복잡성 처리
---
### 3. 적용
1. Route53에서 도메인 구입
2. ACM에서 SSL 인증서 발급 및 호스팅 영역에 레코드 등록 
3. Target group 생성 
4. application load balancer 생성 및 security 정책 설정
5. Route53의 domain A 레코드 변경