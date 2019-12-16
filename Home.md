# 02 Mapper XML파일 설정 
## 2.1 SQL Mapper XML 기본 설정 
- SqlMapConfig.xml : Mybatis 메인 환경설정 파일. 어떤 DBMS와 커넥션을 맺을지, 어떤 SQL Mapper XML파일이 등록되어 있는지. 
- SqlMap.xml
### Mapper XML 파일 구조 
- \<mapper\> 
    - 루트
    - namespace="..." 
### \<select\> 엘리먼트 
(1) id 속성 
- 나중에 DAO 클래스에서 특정 아이디로 SQL 실행해야 하기 때문에, **필수 & unique (namespace고려햐여)** 
(2) parameterType 속성 
- SQL 실행에 필요한 데이터를 받기 위해 사용 
- 일반적으로 기본형이나 VO 형태의 클래스 사용. VO의 경우 `#{변수명}`
- VO는 SqlMapConfig.xml dp <typeAlias> 로 간결하게 
- parameterType 속성은 생략 가능하다. 
- 여러개 쓰려면 보통은 VO 나 [HashMap](https://opens.kr/19)으로 넘기는데 [이렇게 넘길 수도 있음](https://m.blog.naver.com/PostView.nhn?blogId=cir213&logNo=221214715748&categoryNo=12&proxyReferer=https%3A%2F%2Fwww.google.com%2F) 
(3) resultType 속성 
- \<select\> 엘리먼트에서 절대 생략할 수 없음. 

### \<insert\> 엘리먼트 
-하위에 \<insertKey\> 엘리먼트 : 자동 생성된 키를 가져올 수 있다. 
``
### \<update\> 엘리먼트 
- 데이터 수정 시 사용 
### \<delete\> 엘리먼트 
- 데이터 삭제 시 사용 
## 2.2 SQL Mapper XML 추가 설정
### resultMap 속성 사용 
- [JOIN 구문](https://minwoohi.tistory.com/87)을 사용하거나 검색 테이블의 컬럼 이름과 VO의 변수 이름이 다를 때에 사용. 
``
### CDATA Section tkdyd 
- SQL 구문 내에 "/<" 기호를 사용하게 될 가능성이 있기 때문에, 모든 SQL을 CDATA Section으로 처리한다. 
### SQL 대문자로 설정하기 
- 식별성을 높여준다. 

## 2.3 MyBatis JAVA API 

DAO 클래스 구현하기 위해서 -> SqlSession 필요 -> SqlSessionFactory의 객체 생성이 필요 -> SqlSessionFactoryBuilder의 build() 메소드로 가능. 
### 2.3.1 SqlSessionFactoryBuilder Class 
build() 메소드는 Mybatis 설정 파일을 로딩해 SqlSessionFactory 객체를 생성한다. 
Mybatis 설정 파일 로딩을 하기 위해서는 객체가 필요하다. 

```
Reader reader = Resources.getResourceAsReader("설정파일.xml"); 
SqlSessionFactory sessionFactory = new SqlSessionFactoryBuilder().build(reader);
```
### 2.3.2 SqlSessionFactory Class 
- SqlSession 객체를 만드는 공장 역할 
- openSession() 메소드로 SqlSession 객체 얻을 수 있다. 
```
```

### 2.3.3 유틸리티 클래스 작성 
### 2.3.4 SqlSession 객체 
(1) selectOne() 
- 오직 하나의 데이터를 검색하는 SQL구문을 실행할 때 사용. 
- 결과가 두 개 이상일 때 예외가 발생 
```
- statement : {namespace}.{sql_id} 
- parameter 
```
(2) selectList() 
- 여러개 
(3) insert(), update(), delete() 
- 리턴 int : 실행된 구문으로 인해 몇 건의 데이터가 처리되었는지 

# Spring 과 MyBatis 연동 
## 라이브러리 내려받기 
- Mybatis 쪽에서 스프링 연동에 필요한 API를 제공한다.
- \<pom.xml\> 파일에 dependancy 추가 
- Maven Dependancy로 mybatis, mybatis spring 관련 라이브러리 추가 되었는지 확인. 

## MyBatis 설정 파일 복사 및 수정 

## 스프링 연동 설정 
- 스프링 설정파일 (applicationContext.xml)에 SqlSessionFactoryBean 클래스를 Bean 등록하여 SqlSession 객체를 얻을 수 있도록 한다.  
- Mybatis에서 제공하는 클래스이므로 앞장에서처럼 직접 작성할 필요 없음. 
- SqlSessionFactoryBean 객체가 SqlSession 객체를 생성하려면 반드시 DataSource와 sql mapper 정보를 알아야함. setter 인젝션. 

## DAO 클래스 구현방법 1 
 
## DAO 클래스 구현방법 2

## Dynamic SQL으로 검색 처리 
\<id\>라는 동적 요소를 사용하여 조건에 따른 분기 처리가 가능하다. 
