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