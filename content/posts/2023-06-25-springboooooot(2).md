---
title: "Springboooooot(2)"
description: "Entity, ORM과 JPA, Repository, Service, Controller의 역할 정리"
date: 2023-06-25
tags: ["spring"]
link: "/기술/spring/springboooooot(2)/"
---

## Entity

> 데이터베이스 테이블에 대응하는 하나의 클래스

- @Entity: JPA를 사용해 테이블과 매핑할 클래스에 붙여주는 어노테이션
- @Id: Primary Key로 지정할 필드 위에 붙여주는 어노테이션
- @GeneratedValue(Strategy = GenerationType.IDENTITY): 데이터를 저장할 때 해당 속성에 값을 따로 세팅하지 않아도 1씩 자동으로 증가하여 저장

## ORM과 JPA

### ORM(Object-Relational Mapping)

> 객체와 관계형 데이터베이스 간의 매핑을 자동으로 처리해주는 기술  
> Spring에서는 보통 JPA를 이용

### JPA(Java Persistence API)

> ORM 기술에 대한 API 표준 명세  
> 자바에서 ORM을 사용하기 위한 표준 인터페이스

### Spring Data JPA

> Spring Data JPA는 JPA를 Repository 기반으로 간편하고 효율적으로 사용할 수 있는 모듈  
> 사용자가 Repository에 정해진 규칙대로 메소드를 입력하면, Spring이 알아서 해당 메소드 이름에 적합한 쿼리를 날리는 구현체를 만들어 Bean으로 등록  
> Hibernate는 JPA(interface)의 구현체로서 가장 점유율이 높음

## Repository

> Repository는 DB 통신이 필요할 때 사용  
> 함수명으로 기능을 제작  
> 개별 interface를 만들고 JpaRepository라는 interface를 상속  
> JpaRepository의 제네릭 타입으로는 <Entity, PK의 타입>을 지정해주면 Spring Data JPA는 자동으로 스프링의 빈(bean)으로 등록

## Service

> Service에서는 비즈니스 로직 처리 ex) 주문처리, 재고조회 등

- @Service: 루트 컨테이너에 Bean 객체로 생성
- @Transaction: 메소드에 Transactional 어노테이션을 붙이면 해당 범위 내 메소드가 Transcation이 되도록 보장

#### 💡Service를 Controller와 따로 사용하는 이유

Controller에서 바로 Repo로 연결해서 사용하면 코드 중복이 발생하며, 유지 보수가 어려워지며, 재사용성이 저하됨.

## Controller

> 사용자가 웹 브라우저에서 URI로 요청을 보내면, 그 요청을 Controller가 받는다.  
> 사용자의 Request를 전달 받아 요청의 처리를 담당하는 Service를 호출한다.

### RestController

RestController는 @Controller와 @ResponseBody가 합쳐진 형태로 JSON 형태의 객체 데이터를 반환

### HTTP Method 종류

- PostMapping: Body를 통해 서버로 요청 데이터 전송하는 Method **(Create)**
- GetMapping: 리소스 조회 Method **(Read)**
- PutMapping/PatchMapping: 리소스를 대체 하는 Method **(Update)**
- DeleteMapping: 리소스 제거하는 Method **(Delete)**
