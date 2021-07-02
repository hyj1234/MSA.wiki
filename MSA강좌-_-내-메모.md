강사명 : 인경열
https://github.com/inky4832/

LGU_MSA

가. 환경설정

JDK ( 1.8)   --> 기본설정 으로 next next 
https://www.oracle.com/kr/java
https://www.oracle.com/kr/java/technologies/javase/java

STS ( sts 3.9.14 , eclipse 4.15 )
https://github.com/spring-projects/toolsuite-distribution/wiki/Spring-Tool-Suite-3

h2
https://www.h2database.com/html/main.html

나 .리뷰

스프링부트
스프링부트 기반 Spring MVC 
JPA
KafKa

실습 2가지
a. API Composition 
b. CQRS  

========================================
Mavin  : pom.xml      
Gradle : build.p 

1. pom.xml
 mvnrepository.com   < 의존성 관련 자료
2. 환경설정
    application.properties
    application.yml

3. 톰캣 컨테이너  내장 되어 있음 ( boot ) 
   spring-boot-starter-web 을 의존 하면 tomcat 내장  
  확인 방법 >
  @SpringBootApplication 이 내장된 java 를 기동하면 확인 가능  
  기동 방법 :  DemoApplication.java 의 오른쪽 마우스 에서  RunAs > 2.java Aplication   이나 3. Boot 
  http://localhost:8080/

4. 빈 ( 클래스 ) 생성  [ ComponentScan  : 자동 빈 생성 ]
 new X
 가 . 마킹  
   @Controller
   @Componet
   @Service 
   @Repository 
   @ RestController 

  나 . 파일 위치는 반드시  @SpringBootApplication 으로 지정된 빈 패키지 하위에 저장한다.

5. 의종성 주입(Dependency Injection) 
  => 빈간의 접근방법 

  A  빈     B  빈
  
  A에서 B 를 접근하자.


   가. 생성자 이용   ( 자사 사용 방법 )
   나. @Autowired 이용 
                        @Controller          @Service            @Repository
	main ---> XXXcontroller ---> XXXService ----> XXXRepository ---> DB
                     Service 타입               

               포괄하는 개념 : @Component 


/ SpirntMVC /////////////////////////////////////////////////////

1. 내장 톰캣 ==> 기본 port 8080 

    application.properties 로 port 변경 및 추가 정보 설정 

2. 요청 URL
  http://localhost:8090/test/hello
   
 localhost  : 호스트 IP
 8090 : 톰캣prot 번호
 test : 컨택스명( contextpath)
  /  : 서블릿 매핑  ( 내장된 DispatcherServlet 매핑값) - 변경불가 
 hello : request매핑

  http://호스트IP:port번호/contextpath/서블릿매핑/request매핑/자원

3. 클라이언트(브라우저) --> 서버(tomat)

   1). 요청방법
     가 . SOA 방식 ( 일반적인 웹사이트 동작방식, 요청하면 화면에 보인다 ) 
        - get방식
        - post 방식 

                         요청(문자열) 
            브라우저   ----------->     서버
                        <--------------
		html
									
	깜박임이 있음			

     나. Restful 방식 ( ******)
        - get방식  ( select )   => @GetMapping
        - post방식 ( insert )   => @PostMapping
        - put 방식  ( update)  => @PutMapping
        - delete  방식 (delete)  => @DeleteMapping

                         요청(JSON:JavaScript Object Notation)   -> 자바로 저장 @RequestBody  + @Controller 
            브라우저   ----------->     서버
                        <--------------
                          응답(JSON, html전체가 아닌 일부분의 데이터만)    <- 자바   @ResponseBody + @Controller 
             JSON 
                  [값, 값2,... ] 배열
                  {key:value, key:value} 객체
              깜빡임이 없음 
              응답받는 JSON 이용해서 화면에서 데이터를 받음 

    [값, 값2,,, ]{key:value, key:value} ==> 

               
     2) 클라이언트에서 JSON 포맷으로 요청하는 도구
      가. Postman : Crome 의 확장팩
      나. Swagger (*******) - 자바 라이브러리      
      http://localhost:8080/컨택스명/swagger-ui.html

  중요 !!!!
  가. 브라우저(JSON) ---> 자바객체
    @RestController + @RequestBody + 메서드(GET, Post, putt, delete)
    json요청도구 : Postman , Swagger ( **** )

  나. 자바객체 -> 브라우저(JSON)
    @RestController


4. 클라이언트 ---> 서버

  가. 많은 데이터
     - JSON 으로 넘긴다 
      {}
      [{},{}]
    - @RestController + @RequestBody 자바객체 

  나. 소량의 데이터 
    - JSON 없이 url에 입력해서 넘긴다
      http://localhost:8080/hello/값/값2
      http://localhost:8080/hello/userid/값/age/값2	   

     @GetMapping("/hello/{변수}")
     public String hello(@PathVariable String 변수)
    
     @GetMapping("/hello/userid/{변수}/age/{변수2}")
     public String hello(@PathVariable String 변수,
                             @PathVariable String 변수2 )

//////////////////////////////////////////
JPA ( Java Persistence API ) 

1. 기존 개발 
   자바 + SQL 문 이용하여 개발 
    =>  자바객체하고 DB간의 불일치
   ( 상속, 다형성) (자바의 상속.. 표현불가) 
 
2. JPA 
  1)
   자바 + SQL문 대신 자바객체(엔티티: entity ) ==> DB
  ==> 자바객체하고 엔티티간의 일치가 된다
  ==> 반드시 트렌젝션 범위내에서 실행해야 된다. 
         Service클래스 에서 @Transactional 명시해야 된다. 
  2) 아키텍처

   자바 ====> 영속성컨텍스트( persisence context) 

   - 영속성객체
   - 영속성컨텍스트
   - 영속성객체의 라이프사이클

 3) 매핑
  가 . 테이블 매핑

       자바 (@Entity )       ================= DB(테이블)
       자바(변수)             ================= 테이블의 컬럼
       @Id                    ================= PK

 4) JPA 는 스펙이다. 구현제는 아니다. 
    실제 구현체는 hibernate 이다 
    => 의존성 설정이 필요하다.   
    ( 실습 :  JPA01_기본)
    => DB 접속정보 5가지 ( application.prope
                (driver, user,password, url, dialect(방언)) 
 	<property name="hibernate.show_sql" value="true"/> 
 	<property name="hibernate.format_sql" value="true"/> 
 	<property name="hibernate.use_sql_comments" value="true"/> 
    	<property name="hibernate.hbm2ddl.auto" value="create" />   <-  자동으로 테이블 생성 

##############################
2_SpringMVC05_JPA2_SpringDataJPA 
스프링+JPA
Spitng Data

SprintBoot 개발
1. SprintBoot + SprintDataJPA ( 스프링에서 JAP 편리하게 사용하도록 만듬 (
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-data-jpa</artifactId>
		</dependency>

2. 전체구조 

                     @Controller          @Service       @Repository         @Entity     테이블
   브라우저---> XXXcontroller ---> XXXService ----> XXXRepository ---> 엔티티  <-> DB 

3. 실제작업은 crud 인데 .... JpaRepository인터페이스 제공한다.  ==> 구현체는 자동생성

   @Repository
   public interface XXXRepository    extends JpaRepository <엔티티명, Id>{ 

   } 

  1.pom.xml 2. application.

//////////////////////////  2_SpringMVC05_JPA2_SpringDataJPA3_QueryMethod 
유틸리티
1. lombok 라이브러리
   => 엔티티 및 DTO 에서 
   자동으로 setter/getter , 생성자, toString 자동생성 

  
2. 빌더패턴
  ==>   

 3. Entity <===> DTO
   - 하드코딩
   - ModelMapper
   - mapstruct 사용 

 4. 네이밍(naming) 준수
  가. DB 컬럼명은 _사용 
  나. 엔티티 변수명은 camel 표기법 


///////////////////////////////////////
어플리케이션간의 통신 (비동기 통신)

1. 동기 ( 성능 떨어짐)

2. 비동기
    
    부산 user  ---------->  메시징시스템  ----->  서울 Account 
 
    부산은 데이터를 생성하는 곳 : publisher
    서울은 데이터를 소비하는 곳 : subscriber
    pub/sub 구조 

  메시징시스템 ==> kafka 이용   (195page 0
)
//////////////////////////

1. Zookeeper 실행 : kafka 관리역할
2. kafka 실행 ( 메시지 : 이벤트정보 저장 서버) , 최소 3개 
3. 메시지 전송 ( publisher )
4. 메시지 받음 ( subscriber ) 

    kafka_2.13-2.8.0



