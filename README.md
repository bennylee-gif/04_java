# Java 기초와 JDBC 실습

Java 자료형과 객체지향 예제부터 MySQL 결과를 Java 객체로 옮기는 JDBC 실습까지 담은 저장소입니다. [day01](day01/)은 클래스별 콘솔 예제이고, [wonbanking](wonbanking/)은 Gradle이 의존성을 관리하는 별도 프로젝트입니다.

## day01 · 문법과 객체지향

| 코드 | 학습 내용 |
| --- | --- |
| [DataType1.java](day01/src/DataType1.java) | 정수·실수·문자·문자열·불리언과 형 변환 |
| [DataType2.java](day01/src/DataType2.java), [DataType3.java](day01/src/DataType3.java) | 배열과 리스트의 생성 및 수정, Map의 키 조회, Set의 중복 제거, enum을 키로 사용하는 예제 |
| [FlowControl1.java](day01/src/FlowControl1.java)~[FlowControl3.java](day01/src/FlowControl3.java) | `if`, `switch`, 삼항 연산자, 단락 평가와 숫자 변환 예외 처리 |
| [oop](day01/src/oop/) | 컴퓨터 모델과 학생 예제로 추상화·접근 제어·상속 비교 |
| [paymentEx](day01/src/paymentEx/) | 카드와 네이버페이를 공통 `Payment` 타입으로 처리하고 `Refundable`, `instanceof`, 형 변환, 결제 요청 건수를 콘솔에서 확인 |

JDK 21을 준비한 뒤 예제 클래스를 IDE에서 실행하거나, 저장소 루트에서 아래처럼 소스 파일을 직접 실행합니다.

```bash
java day01/src/DataType1.java
java day01/src/DataType2.java
java day01/src/FlowControl1.java
```

`oop`이나 `paymentEx`의 `Main`을 IDE에서 실행할 때는 `day01/src`를 소스 루트로 지정합니다. 결제 실습의 설계 조건은 [요구사항](day01/src/paymentEx/요구사항.txt)에서 확인할 수 있습니다.

## wonbanking · Gradle, Lombok, JDBC

- [build.gradle](wonbanking/build.gradle)은 Java 플러그인과 MySQL Connector/J 8.0.33, Lombok 1.18.30을 선언합니다.
- [Main.java](wonbanking/src/main/java/org/example/Main.java)는 Lombok이 생성한 생성자·접근자·`equals`를 살펴본 뒤 MySQL의 `dept` 조회 결과를 `Dept` 객체 목록으로 옮깁니다. 출력은 첫 두 행을 사용합니다.
- [DBUtil.java](wonbanking/src/main/java/org/example/dbConn/DBUtil.java)는 연결과 리소스 정리를 묶습니다. [JDBCTest.java](wonbanking/src/main/java/org/example/dbConn/JDBCTest.java)는 `executeUpdate`와 `executeQuery`를 비교하며 삭제 실습을 포함하므로 실습용 DB에서 실행합니다.

`wonbanking`으로 이동한 후 Windows에서는 `.\gradlew.bat build`, Bash에서는 `./gradlew build`를 실행합니다. JDBC 예제는 Gradle 프로젝트를 IDE로 열어 해당 `main`을 실행합니다. 로컬 MySQL의 `wonit` 스키마에 `dept(deptno, dname, loc)` 테이블과 최소 두 개의 예제 행을 준비하고, 실행할 클래스의 연결 설정을 로컬 실습 환경에 맞춥니다.
