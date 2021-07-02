강사명: 인경열
공유: https://github.com/inky4832/


1일차
가. 환경설정

  JDK ( 1.8 )
  https://www.oracle.com/kr/java/
https://www.oracle.com/kr/java/technologies/javase/javase-jdk8-downloads.html
  STS ( sts 3.9.14 , eclipse 4.15)
  https://spring.io/tools

  h2
  https://www.h2database.com/html/main.html

 스프링부트 프로젝트 생성
https://start.spring.io/

 나. 리뷰

  스프링부트
  스프링부트 기반 Spring MVC
  JPA
  Kafka

  실습 2가지
  a. API Composition
  b. CQRS

//리뷰내용 정리//////////////////////////////////////////
1. pom.xml
 mvnrepository.com

2. 환경설정
  application.properties
  application.yml
 			    
3. 톰캣 컨테이너 내장	    
spring-boot-starter-web ==> tomcat 내장
http://localhost:8080/

4. 빈(클래스) 생성
  new X
 가. 마킹 ==> 자동으로 생성된다.
    @Controller
    @Component
    @Service
    @Repository
    @RestController
    ..

 나. 파일위치는 반드시  @SpringBootApplication으로 지정된
   빈의 패키지의 하위 패키지에 저장한다.

5. 의존성 주입(Dependency Injection)
   ==> 빈간의 접근방법
   A 빈    B 빈
  A에서 B를 접근하자.
  class A{
    @Autowired  //@Autowired 어노테이션 주입방법1
     B b;
    A(B x){     // 생성자 주입방법2
      b = x;
    }
  }

  가. 생성자 이용 (*****)
     ==> 자사에서 사용하는 방법
  나. @Autowired 이용

	   @Controller           @Service         @Repository
 브라우저 ----> XXXController ------> XXXService ----->XXXRepository--->DB

          Service 타입          Repository타입 

	  포괄하는 개념: @Component

/ SpringMVC/////////////////////////////////

1. 내장톰캣 ==> 기본port 8080
   application.properties로 port변경 및 추가 정보 설정

2. 요청 URL

  http://localhost:8090/test/hello

  localhost: 호스트 IP
  8090: 톰캣port 번호
  test: 컨텍스명 (contextpath)
  /: 서블릿매핑 ( 내장된 DispatcherServlet 매핑값)-변경불가
  hello: request매핑

  http://호스트IP:port번호/contextpath/서블릿매핑/request매핑/자원

3. 클라이언트(브라우저) --> 서버(tomcat)

 1)요청 방법
   가. SOA 방식 ( 일반적인 웹사이트 동작방식, 요청하면 화면에 보인다.)
     - get방식
     - post방식
                요청(문자열,...)
      브라우저 --------------> 서버
             <--------------
	       응답(html)
       실행결과는 화면 깜빡임이 있다.
   나. Restful방식 (******) 
     - get방식 ( select ) ==> @GetMapping
     - post방식 ( insert ) ==>@PostMapping
     - put 방식 ( update)  ==> @PutMapping
     - delete방식 (delete) ==> @DeleteMapping

              요청(JSON:JavaScript Object Notation)
      브라우저 --------------> 서버
             <--------------
	       응답(JSON, html전체가 아닌 일부분의 데이터만)
	JSON표현
	[값, 값2,,...] 배열
	{key:value, key:value} 객체
   실행결과는 화면 깜박임이 없다. 
   응답받은 JSON이용해서 화면에서 값만 바꿈.


            요청(JSON)--> 자바로 저장 @RequestBody + @Controller
      브라우저 --------------> 서버
             <--------------
	       응답(JSON) <--자바   @ResponseBody + @Controller

[값, 값2,,...] ,{key:value, key:value}  ==> 자바코드


 2) 클라이언트에서 JSON 포맷으로 요청하는 도구
   가. Postman : 크롬 확장팩
   나. Swagger (******)-자바 라이브러리
      http://localhost:8080/컨텍스명/swagger-ui.html

 ////////////////////
 중요
 가. 브라우저(JSON) ------> 자바객체
    @RestController + @RequestBody + 메서드(GET,Post,put,delete)
    json요청도구: Postman, Swagger(****)

 나. 자바객체 --> 브라우저(JSON)
    @RestController

4. 클라이언트 --> 서버
 
  가. 많은 데이터
     - JSON으로 넘긴다.
       {}
       [{},{}]
     - @RestController + @RequestBody 자바객체

  나. 소량 데이터
      - JSON없이 url에 입력해서 넘긴다.
    http://localhost:8080/hello/값
    http://localhost:8080/hello/userid/값/age/값2

    @GetMapping("/hello/{변수}")
    public String hello(@PathVariable   String 변수)

    @GetMapping("/hello/userid/{변수}/age/{변수2}")
    public String hello(@PathVariable   String 변수, 
                        @PathVariable   String 변수2 )

////////////////////////////////////////////////////
JPA ( Java Persistence API )

1. 기존 개발

  자바 + SQL문 이용하여 개발 ===> DB
 ==> 자바객체하고 DB간의 불일치
    (상속,다형성) (자바의 상속..표현불가)

2. JPA
  1)
  자바 + SQL문대신 자바객체(엔티티:entity) ==> DB
  ==> 자바객체하고 엔티티간의 일치가 된다.
  ==> 반드시 트랜잭션 범위내에서 실행해야된다.
      Service클래스에서 @Transactional 명시해야 된다.
  2) 아키텍쳐
   자바 ====> 영속성컨텍스트(persisence context) =====> DB
   -영속성객체
   -영속성컨텍스트
   -영속성객체의 라이프사이클
 3) 매핑
  가. 테이블 매핑
     
     자바(@Entity) ============== DB(테이블)
     자바(변수)  ================ 테이블의 컬럼
     @Id       ================ PK

 4) JPA는 스펙이다. 구현체아니다.
    실체 구현체는 hibernate 이다.
    =>의존성 설정 필요하다.
    =>DB접속정보 4가지 ( application.properties 나중에 설정)
/////////////////////////////////
SpringBoot 개발
1. SpringBoot + SpringDataJPA(스프링에서 JAP 편리하게 사용하도록 만듬)
<dependency>
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>

2. 전체구조
            @Controller        @Service    @Repository    @Entity  테이블
 브라우저 --> XXXController --> XXXService -->XXXRepository- 엔티티 <-->DB


3. 실제작업은 crud 인데...  JpaRepository인터페이스 제공한다. ==> 구현체는 자동생성
  @Repository
  public interface XXXRepositroy extends JpaRepository<엔티티명,Id>{

  }

 
/////////////////////
유틸리티 
1. lombok 라이브러리
  ==> 엔티티 및 DTO 에서 
  자동으로 setter/getter, 생성자, toString 자동생성

2. 빌더패턴
  ==> 객체생성해서 값을 설정하는 디자인 패턴

3. Entity <====> DTO
  - 하드코딩
  - ModelMapper 사용
  - mapstruct 사용
4. 네이밍(naming) 준수(******)

   가. DB 컬럼명은 _ 사용
      user_id

   나. 엔티티 변수명은 camel 표기법
      userId
/////////////////////////////////////////