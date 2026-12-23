---
title: "Springboooooot"
description: "HTTP 기본 구조와 Spring Boot의 특징, Bean·IoC·DI 정리"
date: 2023-05-24
tags: ["spring"]
link: "/기술/spring/springboooooot/"
---

![](https://velog.velcdn.com/images/1998/post/e5391fb6-e975-42bf-bfbe-6c254daaee3f/image.png)
## 들어가기 전에

### HTTP?

> HTTP(Hypertext Transfer Protocol)

- HTML 문서를 교환하기 위해 만들어진 통신규약
- 요청/응답(Request/Response) 구조
- **Stateless(상태를 저장하지 않음)**

#### HTTP Request Message

- **Start Line**: HTTP Method(Post, Get, Put...), Request Target(목표 URL), HTTP Version
- **Header**: Request에 대한 추가 정보(Host, User-Agent, Accept, Connection, Content-Type, Connect-Length)
- **Body**: Request의 실제 내용

#### HTTP Response Message

- **Status Line**: HTTP version, Status Code(200, 404...), Status Text("OK", "Not Found")
- **Headers**: Request에 대한 추가 정보(Host, User-Agent, Accept, Connection, Content-Type, Connect-Length)
- **Body**: Request의 실제 내용

## Springboot

> Java를 이용해 엔터프라이즈급 개발을 편리하게 만들어주는 오픈소스 경량급 애플리케이션 프레임워크

Spring은 기능이 많고 설정이 복잡 ➡️ Springboot의 등장

### Springboot의 특징

#### 1. 의존성 관리

Spring은 개발에 필요한 각 모듈의 의존성을 직접 설정  
호환되는 버전을 명시해야 정상 작동 ➡️ Spring Framework의 버전과 다른 라이브러리의 버전까지 고려

Springboot는 Spring-boot-starter라는 의존성을 제공함으로써 각 라이브러리의 자주 사용되고 호환되는 버전을 자동으로 제공

#### 2. 자동 설정

애플리케이션을 개발하는데 필요한 의존성을 추가하면 Springboot가 자동으로 관리

**Bean**: Spring 컨테이너가 관리하는 자바 객체  
**제어의 역전(IOC, Inversion Of Control)**: Spring 컨테이너가 개발자 대신 Bean들을 관리(제어)해주는 행위  
**의존성 주입(DI, Dependency Injection)**: Spring 컨테이너가 한 객체와 다른 객체끼리 의존성을 맺어주는 행위

#### 3. 내장 AWS

Springboot는 Tomcat이라는 WAS(Web Application Server) 기본 내장
