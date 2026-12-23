---
title: "Spring Security"
description: "Spring Security의 기본 기능, 사용자 정의 보안 설정과 로그인 인증 흐름"
date: 2023-07-02
tags: ["spring"]
link: "/기술/spring/spring-security/"
---

## Spring Security란

> 스프링 기반 애플리케이션의 인증과 권한을 담당하는 하위 프레임워크

1. 모든 요청은 인증되어야 자원에 접근 가능
2. 인증 방식은 폼 로그인 방식과 httpBasic 로그인 방식 제공
3. 기본 로그인 페이지 제공
4. application.properties에 기본 계정 설정 가능

```java
    spring.security.user.name = user
	spring.security.user.name = 1234
```

## 문제점

- 계정 추가, 권한 추가, DB 연동의 복잡함
- 기본적인 보안 기능 외에 시스템에서 필요로 하는 더 세부적이고 추가적인 부안기능 필요

## 사용자 정의 보안기능 구현

- SecurityConfig 설정 클래스 생성, 인증/인가 API를 만들어 보안성을 높일 수 있다.

```java
@Configuration //환경설정을 의미하는 어노테이션
@EnableWebSecurity //모든 요청 URL이 스프링 시큐리티의 제어를 받도록 만드는 어노테이션
//내부적으로 SpringSecurityFilterChain이 동작, URL 필터 적용
public class SecurityConfig extends WebSecurityConfigurerAdapter {
	@Override
    protected void configure(HttpSecurity http) throws Exceprion {
    http
    	.authorizeRequests() //요청에 의한 보안검사 시작
        .anyRequest().authenticated() //어떠한 요청이라도 보안검사
    .and()
    	.formLogin(); //보안 검증은 formLogin 방식
        .
        .
      	.
```

## Login Validation Flow

![](https://velog.velcdn.com/images/1998/post/883915a1-7ead-4763-ba5d-fe073cd160df/image.png)

- 인증처리 필터(UsernamePasswordAuthenticatioFilter)는 Form 인증처리를 하는 필터로 인증 전과 후의 작업들을 관리
- 인증처리 전에는 사용자 인증정보를 담아 전달하며 인증 처리를 맡기고(AuthenticationManager), 성공한 인증객체를 반환받아 **전역적으로 인증객체를 참조할 수 있도록 설계된** SecurityContext에 저장, SuccessHandler를 통해 인증 성공 후의 후속 작업들을 처리
