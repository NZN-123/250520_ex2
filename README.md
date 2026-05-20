# 🚀 [프로젝트 이름]

> **Spring Boot 기반의 [프로젝트 한 줄 설명 또는 핵심 가치] 서비스입니다.**
>
> 본 프로젝트는 포트폴리오용으로 제작되었으며, 자바 스프링 부트를 활용한 백엔드 애플리케이션의 설계부터 배포까지의 과정을 담고 있습니다.

---

## 📌 목차
1. [프로젝트 소개 (Overview)](#1-프로젝트-소개-overview)
2. [기술 스택 & 시스템 아키텍처 (Tech Stack & Architecture)](#2-기술-스택--시스템-아키텍처-tech-stack--architecture)
3. [핵심 기능 (Key Features)](#3-핵심-기능-key-features)
4. [데이터베이스 설계 (ERD)](#4-데이터베이스-설계-erd)
5. [기술적 도전 및 트러블슈팅 (Technical Challenges)](#5-기술적-도전-및-트러블슈팅-technical-challenges)
6. [시작 가이드 (Getting Started)](#6-시작-가이드-getting-started)

---

## 1. 프로젝트 소개 (Overview)
- **개발 기간**: 2026.05 ~ 2026.06 (약 4주)
- **개발 인원**: 백엔드 개발자 1명 (개인 프로젝트)
- **기획 배경**:
  - 실제 비즈니스 모델(예: e-커머스, 예약 시스템 등)을 참고하여 대용량 트래픽 처리 및 데이터 정합성 문제를 해결하기 위해 시작한 프로젝트입니다.
  - 단순 CRUD를 넘어, 실무에서 발생할 수 있는 동시성 이슈 및 성능 병목 현상을 진단하고 개선하는 데 초점을 맞추었습니다.

---

## 2. 기술 스택 & 시스템 아키텍처 (Tech Stack & Architecture)

### 🛠 Tech Stack
| 분류 | 기술 기술 (Stack) | 상세 용도 / 역할 |
| :--- | :--- | :--- |
| **Language** | Java 17 | 객체 지향 프로그래밍 구현 |
| **Framework** | Spring Boot 3.x, Spring Data JPA | 핵심 애플리케이션 프레임워크 및 ORM |
| **Database** | MySQL 8.0, Redis | 메인 데이터 저장소 및 캐시/세션 스토어 |
| **Security** | Spring Security, JWT | 사용자 인증 및 인가 처리 |
| **Build & Test** | Gradle, JUnit5, Mockito | 빌드 및 테스트 자동화 |
| **CI/CD** | GitHub Actions, Docker, AWS EC2 | 무중단 배포 및 가상화 환경 구축 |

### 🏗 System Architecture
```mermaid
graph TD
    Client[Client / Web-App] -->|HTTPS| Nginx[Nginx Reverse Proxy]
    Nginx -->|Load Balancing| SpringBoot1[Spring Boot App Instance 1]
    Nginx -->|Load Balancing| SpringBoot2[Spring Boot App Instance 2]
    
    SpringBoot1 -->|Read/Write| MySQL[(MySQL Primary DB)]
    SpringBoot2 -->|Read/Write| MySQL
    
    SpringBoot1 -.->|Caching / Session| Redis[(Redis Cash Store)]
    SpringBoot2 -.->|Caching / Session| Redis
```

---

## 3. 핵심 기능 (Key Features)
*포트폴리오 심사위원이 한눈에 파악할 수 있도록 대표적인 비즈니스 로직 및 기능 중심 기술을 요약합니다.*

- **🔐 보안 및 사용자 인증 시스템**
  - JWT 기반의 Stateless 로그인 구현 (Access Token & Redis 기반 Refresh Token 만료 관리)
  - Spring Security 필터 체인을 통한 API 엔드포인트별 인가 처리
- **🛒 [핵심 비즈니스 기능 예시: 선착순 쿠폰 발급/주문 프로세스]**
  - 분산 락(Redisson)을 사용한 동시성 제어 및 주문 정합성 보장
  - Redis Queue를 연동하여 대기열 시스템 도입 및 트래픽 부하 분산
- **🔍 실시간 검색 및 필터링**
  - JPA Specification 및 Querydsl을 활용한 동적 다중 조건 검색 지원

---

## 4. 데이터베이스 설계 (ERD)
*데이터베이스 구조와 각 테이블 간의 관계(N:M, 1:N)를 명확히 표현합니다.*

```mermaid
erDiagram
    USER ||--o{ ORDER : "places"
    USER {
        Long id PK
        String email
        String password
        String role
    }
    ORDER ||--|{ ORDER_ITEM : "contains"
    ORDER {
        Long id PK
        Long user_id FK
        String status
        LocalDateTime order_date
    }
    PRODUCT ||--o{ ORDER_ITEM : "ordered_in"
    PRODUCT {
        Long id PK
        String name
        int price
        int stock_quantity
    }
    ORDER_ITEM {
        Long id PK
        Long order_id FK
        Long product_id FK
        int quantity
        int order_price
    }
```

---

## 5. 기술적 도전 및 트러블슈팅 (Technical Challenges)
*면접관이 가장 관심 있게 보는 항목입니다. 단순히 '기능을 구현했다'가 아니라 **'문제를 마주했고, 분석하여, 최적의 방법으로 해결했다'**는 흐름으로 작성합니다.*

### 💥 [이슈 1] 선착순 쿠폰 발급 시 동시성 이슈 및 데이터 부정합 발생
- **문제 현상 (Problem)**: 100개 한정 쿠폰 발급 이벤트 진행 시, 다수의 사용자 요청이 동시에 유입되자 실제 한정 수량을 초과하여 120개 이상의 쿠폰이 발급되는 동시성 문제 확인.
- **원인 분석 (Cause)**: 각 스레드가 데이터베이스의 재고 값을 조회(Select)하고 갱신(Update)하는 사이의 경쟁 상태(Race Condition) 발생.
- **해결 방안 (Solution)**:
  - 1안: `Pessimistic Lock (비관적 락)` -> DB 트랜잭션 대기 병목으로 전체 성능 저하 가능성 높음.
  - 2안: `Redis (Redisson) 분산 락` -> 분산 환경에서 데드락 발생 확률을 최소화하고 Lock 획득 시 타임아웃을 설정할 수 있어 효율적이라 판단하여 채택.
- **결과 및 성과 (Result)**: 1,000명의 가상 사용자로 동시성 테스트(JMeter) 진행 결과, **한정 수량 100개가 정확히 차감**되었으며 데이터 부정합 오류율 0% 달성.

---

## 6. 시작 가이드 (Getting Started)

### Prerequisites
- Java 17
- MySQL 8.0+
- Redis 6.x+

### Installation & Run

1. **저장소 클론**
   ```sh
   git clone https://github.com/[Your-GitHub-ID]/[Your-Repository].git
   cd [Your-Repository]
   ```

2. **환경 변수 설정 (`src/main/resources/application-local.yml` 생성)**
   ```yaml
   spring:
     datasource:
       url: jdbc:mysql://localhost:3306/db_name?useSSL=false&serverTimezone=UTC
       username: your_username
       password: your_password
     data:
       redis:
         host: localhost
         port: 6379
   ```

3. **프로젝트 빌드 및 실행**
   ```sh
   ./gradlew clean build
   ./gradlew bootRun
   ```

4. **API 문서 확인**
   - 애플리케이션 실행 후 웹 브라우저에서 `http://localhost:8080/swagger-ui/index.html` 접속
