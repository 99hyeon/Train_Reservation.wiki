# Japtangjjigae wiki HOME

안녕하세요, **Japtangjjigae Backend** 위키입니다! 🤗 <br>
하고 싶은 걸 다 해보자!라는 생각으로 잡탕찌개라는 이름을 지었는데 <br>
어쩌다보니 기차 예매 프로젝트가 되어버린 저의 소박한 프로젝트네요ㅎㅎ <br>
해당 위키는 Japtangjjigae 프로젝트의 구조와 개발 가이드를 문서화한 공간인데 한 번 둘러보고 가세요. <br>


## 목차
1. [🛠 기술 스택](#-기술-스택)
2. [🎯 프로젝트 목표 & 핵심 설계 포인트](#-프로젝트-목표--핵심-설계-포인트)
3. [📘 기능 명세](#-기능-명세)
4. [📂 폴더 구조](#-폴더-구조)
5. [🛢 ERD](#-erd)
6. [🔐 OAuth2 인증 흐름](#-oauth2-인증-흐름)
7. [❗ 에러 처리 정책](#-에러-처리-정책)
8. [📘 API 명세](#-api-명세)
9. [📂 브랜치 전략](#-브랜치-전략)
10. [📝 커밋 컨벤션](#-커밋-컨벤션)
11. [🛠 코드 컨벤션](#-코드-컨벤션)
12. [📄 기타 문서](#-기타-문서)
---

## 🛠 기술 스택

| 분류      | 기술                                                       |
|-----------|------------------------------------------------------------|
| Language  | Java 21                                                    |
| Framework | Spring Boot 3.5.4, Spring Security, Spring Data JPA             |
| DB        | MySQL                                                      |
| Cache / In-Memory | Redis             |
| Auth      | OAuth2(Kakao / Naver), JWT (Refresh)                    |
| Build Tool       | Gradle                                            |
| Test | Junit5, Mockito, MockMvc             |
| Load Test | k6            |
| Version Control  | Git / GitHub                                      |

<!-- | Infra     | AWS EC2(Docker container: Spring Boot, MySQL), Nginx, AWS S3, CloudFront, Route53     |
| CI/CD     | GitHub Actions, Docker, Discord webhooks                 | -->
<br>
<br>

## 🎯 프로젝트 목표 & 핵심 설계 포인트
### 목표
- 동시 요청이 몰리는 환경에서도 **좌석 중복 예약 없이** 안정적으로 예매 처리
- “예매 도메인” 특성(좌석/구간/만료/결제)을 **정책으로 문서화**하고 코드로 일관되게 반영

### 핵심 설계 포인트(요약)
- **구간 단위 좌석 점유 모델**: 출발~도착 “구간 겹침”을 고려한 좌석 홀드/예약 판단
- **Redis 기반 홀드(TTL)**: 홀드 만료 자동 해제 + 장바구니 TTL 연동
- **JWT Stateless 인증**: Access Token(헤더) + Refresh Token(HttpOnly 쿠키) 기반 재발급
- **에러 응답 포맷 통일**: ResponseCode 기반 메시지/코드 표준화 + 예외 핸들링 일원화
- **부하테스트 기반 개선**: k6로 병목 파악 → 쿼리/캐시/구조 개선 포인트 정리

<br>
<br>

## 📘 기능 명세
| 기능 분류 | 기능 설명 |
|---|---|
| 회원/인증 | OAuth2 소셜 로그인(Kakao/Naver), JWT 기반 인증(Stateless), 토큰 재발급 |
| 기차 조회 | 출발역/도착역/날짜/시간 기반 조회, 정차역 순서(stopOrder) 기반 유효 노선 필터링, 페이징 조회 |
| 좌석 조회 | 객차→좌석 구조 조회, 요청 구간(dep~arr) 기준 좌석 가능 여부 계산 |
| 좌석 홀드 | Redis TTL 기반 홀드, 구간 겹침 검사로 중복 홀드 방지, 만료 시 자동 해제 |
| 장바구니 | Redis 기반 장바구니, 좌석 담기/조회/제거, 홀드 TTL과 연동된 만료 처리 |
| 결제/티켓 | KakaoPay Ready/Approve 연동, 결제 상태 관리, 결제 성공 시 좌석 확정 및 티켓 발급 |
| 공통 | Swagger 문서화, 예외/에러 응답 포맷 통일, 테스트(MockMvc/단위), k6 부하테스트 |

<br>
<br>

## 📂 폴더 구조
```text
📦 src
 ┣ 📂main
 ┃ ┣ 📂java/com.example.japtangjjigae
 ┃ ┃ ┣ 📂cart          # 장바구니 도메인 (좌석 담기/조회 등)
 ┃ ┃ ┣ 📂config        # 전역 설정 (Swagger, Security 등)
 ┃ ┃ ┣ 📂exception     # 예외/에러 처리
 ┃ ┃ ┣ 📂global        # 공통 모듈 (BaseEntity, 초기 데이터 세팅 등)
 ┃ ┃ ┣ 📂jwt           # JWT 발급/검증 및 토큰 관련 필터/유틸 로직
 ┃ ┃ ┣ 📂kakaopay      # 카카오페이 결제 연동
 ┃ ┃ ┣ 📂oauth2        # oauth2 로그인 처리
 ┃ ┃ ┣ 📂order         # 주문 도메인 
 ┃ ┃ ┣ 📂redis         # Redis Store 모음
 ┃ ┃ ┣ 📂station       # 역(Station) 도메인
 ┃ ┃ ┣ 📂ticket        # 기차 티켓 도메인
 ┃ ┃ ┣ 📂token         # 토큰 관련 도메인
 ┃ ┃ ┣ 📂train         # 기차/운행 도메인
 ┃ ┃ ┗ 📂user          # 사용자 도메인
 ┃ ┃  
 ┃ ┣ 📂resources
 ┃ ┃ ┣ 📜application.yml         # 기본 설정
 ┃ ┃ ┣ 📜application-secret.yml  # 민감 정보 설정
 ┃ ┃ ┗ 📜application-test.yml    # 테스트 환경 설정
 ┣ 📂test
 ┃ ┗ 📂...             # 각 도메인별 테스트 코드

```
<br>
<br>

## 🛢 ERD
- 추가 예정
<br>
<br>

## 🔐 OAuth2 인증 흐름
로그인 흐름(요약)
1. 클라이언트가 `/oauth2/authorization/{provider}`로 로그인 시작
2. Provider(Kakao/Naver) 인증 후 Redirect → 우리 서버 callback 진입
3. `CustomOAuth2UserService`에서 사용자 정보 로딩/회원가입 처리
4. 성공 시 JWT 발급
   - Access Token: Response Header
   - Refresh Token: `HttpOnly; Secure; SamSite=None`쿠키
   - Refresh Token은 서버 저장소(DB/Redis 등)에도 저장(정책에 따라)
5. 이후 요청은 Access Token으로 인증, 만료 시 Refresh Token으로 재발급

<br>
<br>

## ❗ 에러 처리 정책
- 추가 예정

<br>
<br>

## 📘 API 명세
- Swagger 주소: (추가 예정)
- 로컬 예시: http://localhost:8080/swagger-ui/index.html
<br>
<br>

## 📂 브랜치 전략
- 추가 예정
<br>
<br>

## 📝 커밋 컨벤션
- 추가 예정
<br>
<br>

## 🛠 코드 컨벤션
- 기본적으로 [Google Java Style Guide](https://google.github.io/styleguide/javastyle.html)를 따릅니다.
- 단, 탭 사이즈는 2에서 **4**로 변경하여 사용합니다.
<br>
<br>

## 📄 기타 문서 (추가 예정)
- 트러블슈팅, 성능 테스트 결과, 개선 기록 등 추가 예정

