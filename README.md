# 📚 StudyMate

> **오늘의 공부 기록을 남기고 성취감을 공유하는 학습 인증 커뮤니티**

## 🌐 배포 주소 및 테스트 계정
- **서비스 URL:** http://43.202.8.142:8080
- **기술 블로그:** [개발 및 배포 기록 보러가기](https://blog.naver.com/hyebin0319)
- **테스트 계정:** ID `test1@test.com` / PW `test1` *(별도 회원가입 없이 글 작성 및 조회 테스트 가능)*

---

## 🛠 기술 스택 (Tech Stack)
- **Backend:** Java 17, Spring Boot 3.5.6, Spring Data JPA, Spring Security 6, Validation, Lombok
- **Frontend:** Thymeleaf, HTML5, CSS3, JavaScript
- **Database:** MySQL 8.0 (AWS RDS)
- **Infra & Deploy:** AWS EC2 (Amazon Linux 2023), Git / GitHub

---

## 📂 패키지 구조
```text
com.studymate.studymate
├── board       # 게시글 CRUD, 조회수 어뷰징 방지, 검색 및 페이징 (Controller, Service, Repository, Entity)
├── user        # 회원 엔티티, Repository, Spring Security 인증 처리 (CustomUserDetailsService)
├── dto         # 요청/응답 데이터 전송 객체 (BoardRequest/Response, UserJoin/LoginRequest)
├── exception   # 전역 예외 처리 핸들러 (GlobalExceptionHandler)
└── config      # Spring Security 보안 설정 및 루트 컨트롤러 (SecurityConfig, Main/User/ViewController)
```

---

## ✨ 주요 기능 및 구현 포인트

### 1. 회원 인증 및 계정 관리 (Spring Security)
- **회원가입 및 유효성 검증:** `@Valid`와 `BindingResult`를 활용해 입력값 형식 검증 및 이메일 중복 체크 구현, 비밀번호는 `BCrypt`로 암호화 저장
- **이중 보안 제어 (인증 및 인가):** `SecurityConfig`를 통해 비로그인 사용자의 접근을 제한하고, 서비스 계층에서 작성자 본인 이메일 일치 여부를 검증해 타인의 수정·삭제 요청 차단(`AccessDeniedException`)
- **안전한 회원 탈퇴:** 데이터 무결성을 위해 DB 물리 삭제 대신 **Soft Delete(`isDeleted = true`)** 처리 후 `SecurityContextLogoutHandler`로 즉시 세션 만료 및 로그아웃

### 2. 학습 인증 게시판 (CRUD & 검색/페이징)
- **트랜잭션 분리 및 게시글 CRUD:** `@Transactional(readOnly = true)`를 기본으로 조회 성능을 최적화하고 쓰기 작업만 별도 트랜잭션으로 분리하여 공부 기록 작성·상세 조회·수정·삭제 구현
- **목록 조회 최적화:** Spring Data JPA의 `Pageable`을 적용한 최신순 페이징 처리 및 제목/내용/제목+내용 조건별 키워드 검색 기능 구현
- **조회수 중복 증가(어뷰징) 방지:** HTTP 쿠키(`viewedBoards`, 24시간 만료)에 조회한 게시글 ID를 기록하여 새로고침 연타로 인한 조회수 조작 방지

### 3. 공통 예외 처리 및 사용자 경험(UX)
- `@ControllerAdvice`(`GlobalExceptionHandler`)를 통해 존재하지 않는 게시글 접근(`NoSuchElementException`)이나 권한 오류 발생 시 일관된 에러 페이지(`error.html`)로 안내

---

## 🔥 트러블슈팅 (Troubleshooting)

### Part 1. 기능 및 사용자 경험(UX) 개선

#### 1. 대량 데이터 삽입 시 게시글 정렬 순서 불규칙 현상
- **원인:** 더미 데이터 100건 일괄 삽입 테스트 중, 기존 정렬 기준인 `createdAt`(작성일)이 동일 시간으로 기록되어 목록 순서가 섞이는 현상 발생
- **해결:** 정렬 기준을 절대적인 순차성을 보장하는 DB PK(`id` 내림차순)로 변경하고, 카테시안 곱 기반 시퀀스 SQL 및 `DATE_ADD`를 활용해 데이터 정합성 검증 완료
- 👉 [상세 해결 과정 보러가기 (스마트 페이징 및 정렬 트러블슈팅)](https://blog.naver.com/hyebin0319/224462973724)

#### 2. 스마트 페이징 구현 및 검색 상태 유지
- **원인:** 전체 페이지 번호가 한 번에 노출되거나 중복 출력되는 문제, 그리고 검색 후 상세 페이지에서 '목록'으로 복귀 시 검색 조건과 페이지 번호가 초기화되는 UX 불편 발생
- **해결:** `(현재페이지 / 5) * 5` 공식을 적용한 5개 단위 윈도우 페이징 로직 구현 및 `ViewBoardController`와 Thymeleaf 링크에 `page`, `searchKeyword` 파라미터를 전달해 기존 탐색 위치 복귀 지원
- 👉 [상세 해결 과정 보러가기 (스마트 페이징 및 검색 상태 유지)](https://blog.naver.com/hyebin0319/224462973724)

---

### Part 2. AWS 배포 및 서버 인프라

#### 3. AWS 프리티어(t3.micro) 빌드 시 메모리 부족 멈춤 현상
- **원인:** RAM 1GB 환경에서 Gradle 빌드 실행 시 메모리 고갈로 인해 EC2 인스턴스 응답 없음 발생
- **해결:** 2GB 가상 메모리(Swap File)를 생성 및 활성화하여 안정적인 프로젝트 빌드 환경 구축
- 👉 [상세 해결 과정 보러가기 (AWS 배포 6편)](https://blog.naver.com/hyebin0319/224473710331)

#### 4. EC2 서버 빌드 시 `gradle-wrapper.jar` 누락 오류
- **원인:** `.gitignore` 설정으로 바이너리 파일인 `gradle-wrapper.jar`가 원격 저장소에서 제외되어 `./gradlew` 실행 불가
- **해결:** 서버에 Gradle 8.5 공식 바이너리를 직접 다운로드 및 압축 해제하여 빌드 수행
- 👉 [상세 해결 과정 보러가기 (AWS 배포 6편)](https://blog.naver.com/hyebin0319/224473710331)

#### 5. 운영 DB 보안 관리 및 설정 충돌 방지
- **원인:** 로컬 개발 환경(`localhost`)과 운영 서버(`AWS RDS`)의 `application.properties` 설정 분리 및 민감 정보 보호 필요
- **해결:** `git rm --cached`로 원격 저장소 추적을 해제하고 `.gitignore`에 등록하여 서버 설정 덮어쓰기 및 DB 계정 노출 방지
- 👉 [상세 해결 과정 보러가기 (AWS 배포 7편)](https://blog.naver.com/hyebin0319/224484213559)

---

## 🎬 핵심 기능 시연 영상

https://youtu.be/yTB2jzXoOhs
