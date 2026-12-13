# ITMan (아이티맨) — 기업 IT 자산 관리 시스템

> **Enterprise IT Asset Management System** built on eGovFramework 4.2 (Spring MVC · MyBatis · MySQL)

ITMan은 회사(그룹) 단위로 IT 자산과 그 자산을 사용하는 임직원 정보를 한곳에서 관리하는 웹 애플리케이션입니다.
노트북, 모니터, 소프트웨어 라이선스 같은 자산의 구매 정보, 위치, 상태, 사용자를 등록하고, 자산이 바뀔 때마다 이력을 남깁니다.
대시보드에서는 상태별 자산 수와 최근 변경 이력을 한눈에 보여 줍니다.

---

## 목차

- [스크린샷](#스크린샷)
- [주요 기능](#주요-기능)
- [기술 스택](#기술-스택)
- [아키텍처](#아키텍처)
- [프로젝트 구조](#프로젝트-구조)
- [시작하기](#시작하기)
- [사용 방법](#사용-방법)
- [라이선스](#라이선스)

---

## 스크린샷

> 화면에 보이는 회사, 직원, 자산은 모두 시연용 가상 데이터입니다.

| 로그인 | 그룹(회사) 선택 |
| --- | --- |
| ![로그인](docs/screenshots/01-login.png) | ![그룹 선택](docs/screenshots/02-group.png) |
| **대시보드** | **자산 목록** |
| ![대시보드](docs/screenshots/03-dashboard.png) | ![자산 목록](docs/screenshots/04-asset-list.png) |
| **자산 상세** | **자산 등록** |
| ![자산 상세](docs/screenshots/05-asset-detail.png) | ![자산 등록](docs/screenshots/06-asset-register.png) |
| **직원 관리** | |
| ![직원 관리](docs/screenshots/07-employee-list.png) | |

---

## 주요 기능

### 계정 및 그룹
- **회원가입·로그인**: 이메일 인증 코드로 가입하며, 비밀번호는 BCrypt로 해시해 저장합니다.
- **계정 찾기**: 이메일 찾기, 이메일 인증을 통한 비밀번호 재설정, 마이페이지에서 정보 수정과 탈퇴를 지원합니다.
- **그룹(회사) 관리**: 한 사용자가 여러 그룹을 만들고 그룹 사이를 전환할 수 있습니다. 모든 자산과 임직원 데이터는 그룹별로 따로 관리됩니다.

### 자산 관리
- **자산 등록·조회·수정·삭제**: 자산명, 분류, 상태, 위치, 사용자(임직원), 구매처, 구매일, 가격, 이미지를 관리합니다.
- **항목별 인라인 수정**: 자산 상세 화면에서 팝업으로 필드 하나만 바꿀 수 있습니다.
- **자산 이력(Audit Log)**: 자산 정보가 바뀔 때마다 변경 내역을 `ITM_ASS_LOG`에 기록하고 이력 화면에서 보여 줍니다.
- **검색과 페이지네이션**: 조건별 검색과 목록 페이지 나누기를 지원합니다.
- **엑셀 다운로드**: 자산 분류 목록을 엑셀 파일로 내려받을 수 있습니다.

### 기준 정보(마스터 데이터)
- 자산 분류, 자산 상태, 위치, 구매처
- 부서, 직위, 재직 상태

### 임직원 관리
- 임직원 등록·조회·수정·삭제 (사번, 이름, 부서, 직위, 재직 상태, 연락처, 이메일)
- 임직원별 보유 자산 확인

### 대시보드
- 자산 상태별 수량과 최근 자산 변경 이력을 한 화면에 보여 줍니다.

---

## 기술 스택

| 구분 | 기술 |
| --- | --- |
| Language | Java 8 |
| Framework | 전자정부 표준프레임워크(eGovFramework) 4.2.0, Spring Framework 5.3.27 (Spring MVC) |
| Persistence | MyBatis (eGovFramework `psl.dataaccess`), Apache Commons DBCP2 |
| Database | MySQL 8 (Oracle 매퍼 일부 포함) |
| View | JSP, JSTL, jQuery |
| Security | Spring Security Crypto (BCrypt), 세션 기반 인증 |
| Mail | JavaMail (`spring-context-support`, `javax.mail`) |
| Build / WAS | Maven (WAR 패키징), Apache Tomcat 9 |

---

## 아키텍처

전자정부 표준프레임워크의 계층형 구조인 **Controller → Service → DAO → MyBatis Mapper**를 따릅니다.

![ITMan Architecture](docs/images/architecture.png)

- **요청 흐름**: 모든 요청은 `*.do`로 매핑되고, `UrlBasedViewResolver`가 `/WEB-INF/jsp/` 아래의 JSP를 렌더링합니다.
- **설정**: 루트 컨텍스트는 `classpath*:egovframework/spring/com/context-*.xml`, 서블릿 컨텍스트는 `WEB-INF/config/egovframework/springmvc/egov-com-servlet.xml`에서 불러옵니다.
- **DB 전환**: `Globals.DbType` 값으로 데이터소스와 매퍼 파일(`*_${DbType}.xml`)을 고릅니다.
- **멀티 테넌시**: 모든 업무 테이블에 그룹 키(`GRO_IDX`)가 있어 회사별 데이터를 분리합니다.

### 주요 테이블

| 테이블 | 설명 |
| --- | --- |
| `ITM_MEMBER` | 서비스 회원 |
| `ITM_EMAIL_CODE` | 이메일 인증 코드 |
| `ITM_GROUP` | 그룹(회사) |
| `ITM_ASSET` | 자산 |
| `ITM_ASSET_CATEGORY` | 자산 분류 |
| `ITM_STATE` | 자산 상태 |
| `ITM_LOCATION` | 자산 위치 |
| `ITM_SUPPLIER` | 구매처 |
| `ITM_ASS_LOG` | 자산 변경 이력 |
| `ITM_EMPLOYE` | 임직원 |
| `ITM_DIVISION` | 부서 |
| `ITM_POSITION` | 직위 |
| `ITM_EMP_STATE` | 재직 상태 |

---

## 프로젝트 구조

```text
DRINK2/
├── pom.xml
├── docs/                             # README용 스크린샷, 아키텍처 이미지
└── src/main/
    ├── java/egovframework/
    │   ├── itman/                    # ITMan 업무 모듈
    │   │   ├── asset/                #   자산 (+ category, log)
    │   │   ├── auth/                 #   로그인·이메일 인증
    │   │   ├── dashboard/            #   대시보드 통계
    │   │   ├── division/             #   부서
    │   │   ├── employee/             #   임직원
    │   │   ├── Estate/               #   재직 상태
    │   │   ├── group/                #   그룹(회사)
    │   │   ├── location/             #   위치
    │   │   ├── member/               #   회원
    │   │   ├── position/             #   직위
    │   │   ├── state/                #   자산 상태
    │   │   ├── supplier/             #   구매처
    │   │   └── web/                  #   메인·공통 모델
    │   │       # 각 모듈: web/(Controller) · service/(Interface, VO) · service/impl/(ServiceImpl, DAO)
    │   ├── com/cmm/                  # eGovFramework 공통 컴포넌트 (파일, 예외, 페이지네이션 등)
    │   ├── let/utl/                  # 공통 유틸리티
    │   └── usr/com/                  # 세션, 암호화(AES256, SHA256) 유틸, 인증 인터셉터
    ├── resources/
    │   ├── egovframework/
    │   │   ├── mapper/egov/itman/    # MyBatis SQL 매퍼 (*_SQL_mysql.xml)
    │   │   ├── spring/com/           # Spring 컨텍스트 설정 (datasource, mapper, transaction 등)
    │   │   ├── message/              # 다국어 메시지
    │   │   └── egovProps/            # globals.properties (직접 만들어야 함, git 제외)
    │   └── log4j2.xml
    └── webapp/
        ├── WEB-INF/
        │   ├── config/egovframework/springmvc/   # DispatcherServlet 설정
        │   ├── jsp/itman/            # 화면 (ingroup/, popup/, user/, _inc/)
        │   └── web.xml
        └── itman_static/             # CSS, 이미지, JS
```

---

## 시작하기

### 사전 요구 사항
- JDK 8
- Maven 3.6 이상
- MySQL 8.x
- Apache Tomcat 9.x (Servlet 4.0 / `javax.*`)
- 메일 발송용 SMTP 계정

### 1. 데이터베이스 준비
MySQL에 스키마를 만들고 [주요 테이블](#주요-테이블)에 나온 테이블을 생성합니다.
DDL은 이 저장소에 들어 있지 않습니다. 컬럼 정의는 `src/main/resources/egovframework/mapper/egov/itman/`의 매퍼와 `*VO.java`를 참고하세요.

### 2. `globals.properties` 작성
`src/main/resources/egovframework/egovProps/globals.properties`를 만듭니다. 이 파일은 `.gitignore`에 들어 있어 커밋되지 않습니다.

```properties
Globals.DbType=mysql
Globals.DriverClassName=com.mysql.cj.jdbc.Driver
Globals.Url=jdbc:mysql://localhost:3306/itman?serverTimezone=Asia/Seoul&characterEncoding=UTF-8
Globals.UserName=<db-user>
Globals.Password=<db-password>

Globals.siteUrl=http://localhost:8080
Globals.fileStorePath=<업로드 파일 저장 경로>
Globals.fileUpload.Extensions=.jpg.jpeg.png.gif
Globals.File.algorithmKey=<파일 암호화 키>
```

### 3. 메일 설정(`context-mail.xml`) 작성
`src/main/resources/egovframework/spring/com/context-mail.xml`에 `JavaMailSender` 빈을 등록합니다. 이 파일도 git에서 제외됩니다.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
                           http://www.springframework.org/schema/beans/spring-beans.xsd">
    <bean id="mailSender" class="org.springframework.mail.javamail.JavaMailSenderImpl">
        <property name="host" value="smtp.example.com"/>
        <property name="port" value="587"/>
        <property name="username" value="<smtp-user>"/>
        <property name="password" value="<smtp-password>"/>
        <property name="defaultEncoding" value="UTF-8"/>
        <property name="javaMailProperties">
            <props>
                <prop key="mail.smtp.auth">true</prop>
                <prop key="mail.smtp.starttls.enable">true</prop>
            </props>
        </property>
    </bean>
</beans>
```

> 발신자 주소는 `EgovItmanAuthProcServiceImpl`의 `helper.setFrom(...)`에 들어 있습니다. 사용하는 SMTP 계정에 맞게 바꾸세요.

### 4. 빌드와 실행

```bash
mvn clean package
# target/pst_webapp.war 생성
```

- **Tomcat 배포**: 만들어진 WAR를 Tomcat의 `webapps/`에 복사한 뒤 실행합니다.
- **IDE 실행**: Eclipse(eGovFramework 개발환경)나 IntelliJ에서 Maven 프로젝트로 불러와 Tomcat 9 서버에 추가합니다.

실행 후 `http://localhost:8080/<context-path>/`에 접속하면 `/index.do`로 이동합니다.

---

## 사용 방법

1. **회원가입**: `user/join01.do`에서 약관에 동의하고, 이메일 인증 후 계정을 만듭니다.
2. **로그인**: `user/login.do`
3. **그룹 생성**: 첫 로그인 후 회사(그룹)를 만들거나 기존 그룹을 고릅니다. (`group.do`, `user/myGroup.do`)
4. **기준 정보 등록**: 그룹 안에서 자산 분류, 상태, 위치, 구매처, 부서, 직위, 재직 상태를 먼저 등록합니다.
5. **임직원 등록**: `ingroup/emploList.do` → 임직원 추가
6. **자산 등록**: `ingroup/assetWrite.do`에서 자산을 등록하고 담당 임직원과 위치를 지정합니다.
7. **조회와 관리**
   - 자산 목록과 검색: `ingroup/assetList.do`
   - 자산 상세와 항목별 수정: `ingroup/assetView.do`
   - 자산 변경 이력: `ingroup/aHistory.do`
   - 대시보드: `ingroup/dashboard.do`

---

## 라이선스

이 프로젝트에는 아직 별도의 라이선스 파일이 없습니다. 라이선스가 정해지기 전까지 모든 권리는 저작자에게 있습니다.

기반으로 쓴 [전자정부 표준프레임워크](https://www.egovframe.go.kr)와 eGovFramework 공통 컴포넌트(`egovframework.com.*`, `egovframework.let.*`)는 [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0)을 따릅니다.
