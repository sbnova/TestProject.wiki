기초 단계 /
순서

스프링설치 /
스프링페이지생성 -> run 확인 
porperties 조정 /
project fact : java 1.8 ,
java compiler : use check 해제 1.8설정 ,
apply

porm.xml 설정 /
java 버전 확인 -> 1.8, 4.3.8 ,
tomcat 설치 -> 확인 ,
mysql설치 -> workbench ,
porm.xml -> mysql 추가 5.1.41 ,
junit ->4.12

mybatis 연동 /
porm.xml에 ,
mybatis 3.4.4  mybatis-spring 1.3.1 ,
spring-jdbc ${org...} spring-test ${org...} 
추가 ,
root-context 수정 ,
namespace -> aop, context, jdbc, mybatis-spring 추가 ,
db연결 bean 객체 설정

mybatis 연결 /
root-context->sqlSessionFactory ,
resources에 mybatis-config 추가

ex) 무언가 만들시 /
관련 VO 생성 -> Controller -> veiw 만들기 ,
Controller단의 return 값은 출력하고 싶은 veiw단의 jsp등의 이름값

json 데이터 생성시 /
pom.xml /
com.faster.xml.jackson.core -> 2.8.4 추가 

WAS없이 컨트롤러 테스트 /
pom.xml /
servlet 부분 /
(artifactId -> javax.servlet-api ,
version -> 3.1.0 ) 수정 ,
scope 삭제

스프링 + Mybatis
테이블 생성 및 개발 준비
테이블 생성 및 기타 데이터베이스 관련설정
도메인 객체의 설계 및 클래스 작성
DAO 인터페이스의 작성
실행해야 하는 기능을 인터페이스의 정의
XML Mapper의 생성과 SQL 문 작성
XML 작성 및 SQL 작성
MyBatis에서 작성된 XML Mapper를 인식하도록 설계
DAO 구현
DAO 인터페이스를 구현한 클래스 작성
스프링 상에 DAO 등록 및 테스트


1. Database
sql -> table 만들기
2. MemberVO 만들기(table변수 g/s tostring)
3. MemberDAO 만들기 - interface
(getTime, insertMemeber)
4. XMLMapper 작성
dao 관련 sql 작성
5. root-context xml mapper 설정변경
property 추가
name="mapperLocations,
value="classpath:mappers/**/*Mapper.xml
6. DAO 인터페이스 구현
SqlSessionTemplate 설정
->root-context 에서 설정,
MemberDAOImpl 작성
->MemberDAO implement, namespace 가져오기
7. 스프링에 빈으로 등록
root-context-> base-package 설정 
MemeberDAOImpl에 스프링의 빈으로 등록

ex>예제 test 할것

8. Mybatis로그 log4jdbc-log4j2
pom.xml 추가 version 1.16,
root-context 수정 책139p 참조
log4jdbc.log4j2.properties, logback.xml
추가

9. Mybatis #{}문법
MemberDAO 등록,조회 처리 추가
readMember : 조회,
readWithPW : 처리
->memberMapper.xml 추가
#{} 여러속성의 개체일 경우 get or set의미
MemberDAOImpl 추가 override