---
title: "예외 핸들러에 모여 있던 Spring Boot 실패 로그를 던지는 곳으로 옮긴 과정"
description: "예외 핸들러에 몰린 실패 로그를 예외를 던지는 곳으로 옮기고 형식을 통일한 과정"
date: 2026-12-08
tags: ["kimjunyoung.com", "Spring Boot", "Logging"]
link: "/기술/spring/spring-boot-실패-로그를-던지는-곳으로-옮기기/"
---

## 요약

Spring Boot 블로그 API 서버의 로그가 형식이 제각각이고, 실패 로그가 모두 `@RestControllerAdvice`에서 찍혀 어떤 실패인지 읽기 어려웠습니다. 원인은 실패를 발견한 메서드와 로그를 남기는 핸들러가 달라, 핸들러가 응답용 문장을 그대로 로그에 쓰고 있던 것이었습니다. 실패 로그를 예외를 던지는 메서드로 옮기고 `[한글 동작] key=value` 형식과 사유 코드로 통일해 해결했습니다.

## 개발 환경

- 엔진 / 프레임워크: Spring Boot 4.0.9 (Spring Web MVC, Spring Data JPA)
- 언어: Java 17
- 운영체제: 개발 Windows 11, 운영 Docker 컨테이너
- 플랫폼: REST API 서버. 로그 수집기 없이 `docker logs`로 확인
- 사용 패키지: SLF4J + Logback(Spring Boot 기본), Lombok `@Slf4j`
- 발생 시점: 글 수정·삭제 API를 추가한 뒤 서버 로그를 점검할 때

## 문제 상황

글 작성·수정·삭제 API를 만든 뒤 성공과 실패 요청을 보내 로그를 보니 아래처럼 찍혔습니다. (시간, 스레드 등 앞부분 생략)

```txt
INFO  server.PostService                   : 글 작성: id=1, slug=hello, 공개=true
INFO  server.PostService                   : [게시물 수정] id=1, slug=hello, 공개=false
WARN  server.exception.ApiExceptionHandler : slug 중복: 이미 있는 slug입니다: hello
WARN  server.exception.ApiExceptionHandler : 인증 실패: API 키가 맞지 않습니다
DEBUG server.exception.ApiExceptionHandler : 글 없음: Post not found: hello
```

- 같은 종류의 로그인데 형식이 다릅니다. 수정만 `[게시물 수정]`이라 `grep "글 "`으로 찾으면 빠집니다.
- `slug 중복: 이미 있는 slug입니다`처럼 같은 말이 두 번 나오고, 한 줄만 영어입니다.
- 실패 로그의 출처가 전부 `ApiExceptionHandler`입니다. API 키를 검사하는 곳은 `ApiKeyVerifier`인데, 그 파일에는 로그가 없습니다.
- 인증 실패의 사유가 한글 문장으로만 남아서, "틀린 키로 들어온 요청"만 세려면 응답 문구로 검색해야 합니다.

## 처음 의심한 원인

- 로그 메시지 형식을 정해 두지 않아서
- 실패 로그에 요청 정보(메서드, 경로)가 없어서
- 한 요청에서 나온 로그를 묶어 볼 방법이 없어서
- 텍스트 로그라서 검색하기 어려워서

## 시도한 방법

1. 지금 구조(성공은 서비스, 실패는 핸들러)를 두고 메시지 형식만 통일
   - 결과: 부족했습니다. 핸들러는 예외 메시지 하나만 받기 때문에 형식을 맞춰도 실패 사유를 구분해 남길 수 없었습니다.
2. 요청 로그 필터(`OncePerRequestFilter`)에서 메서드와 상태 코드로 레벨을 정해 모든 요청을 한 줄씩 남기기
   - 결과: 적용하지 않았습니다. 상태 코드 401은 알아도 왜 401인지는 모릅니다. 로그를 남기는 곳이 하나 더 늘고, 필터와 핸들러가 같은 실패를 두 번 WARN으로 남기게 됩니다.
3. MDC에 요청 ID를 넣어 한 요청의 로그 묶기
   - 결과: 적용하지 않았습니다. 정리하고 나면 요청 하나가 남기는 로그가 0줄이나 1줄이라 묶을 것이 거의 없습니다. 지금 요청량에서는 스레드 이름과 시간으로 충분합니다.
4. JSON 구조화 로깅(`logging.structured.format.console`)
   - 결과: 적용하지 않았습니다. 수집기 없이 `docker logs`를 눈으로 읽기 때문에 텍스트가 더 읽기 쉽습니다.
5. 실패 로그를 예외를 던지는 메서드로 옮기기
   - 결과: 해결했습니다. 아래 "해결 방법"에 정리했습니다.

## 실제 원인

실패를 발견한 곳과 로그를 남기는 곳이 달랐습니다.

키가 없는지, 틀렸는지, 서버에 키 설정이 빠졌는지는 `ApiKeyVerifier`만 압니다. 하지만 로그는 `ApiExceptionHandler`가 남겼고, 핸들러가 받는 것은 예외 메시지 하나, 즉 응답에 쓸 한글 문장뿐이었습니다.

```java
// ApiKeyVerifier: 실패를 발견하지만 던지기만 한다
if (!MessageDigest.isEqual(apiKey, given.strip().getBytes(StandardCharsets.UTF_8))) {
    throw new UnauthorizedException("API 키가 맞지 않습니다");
}

// ApiExceptionHandler: 문장 하나를 로그와 응답에 같이 쓴다
@ExceptionHandler(UnauthorizedException.class)
public ProblemDetail handleUnauthorized(UnauthorizedException e) {
    log.warn("인증 실패: {}", e.getMessage());
    return ProblemDetail.forStatusAndDetail(HttpStatus.UNAUTHORIZED, e.getMessage());
}
```

그래서 앞말과 문장이 겹치고, 예외마다 언어가 섞이고, 사유를 코드로 구분할 수 없었습니다. 응답은 API를 부른 사람이, 로그는 서버를 운영하는 사람이 읽는데 한 문자열을 같이 쓴 것이 문제였습니다.

## 해결 방법

1. 실패는 예외를 던지기 직전에 그 메서드가 직접 남깁니다. 로그에는 짧은 영어 사유 코드를, 응답에는 지금처럼 한글 문장을 씁니다. API 키 설정이 빠진 경우는 배포 사고라 ERROR로 남깁니다.

```java
@Slf4j
@Component
public class ApiKeyVerifier {

    public void verify(String authorization, String headerKey, String bodyKey) {
        if (apiKey.length == 0) {
            log.error("[인증 실패] reason=no_server_key");
            throw new UnauthorizedException("서버에 API_KEY가 설정되지 않았습니다");
        }
        String given = firstNonBlank(bearer(authorization), headerKey, bodyKey);
        if (given == null) {
            log.warn("[인증 실패] reason=missing_key");
            throw new UnauthorizedException("API 키가 없습니다");
        }
        if (!MessageDigest.isEqual(apiKey, given.strip().getBytes(StandardCharsets.UTF_8))) {
            log.warn("[인증 실패] reason=wrong_key");   // given은 절대 찍지 않는다
            throw new UnauthorizedException("API 키가 맞지 않습니다");
        }
    }
}
```

2. 같은 예외를 여러 곳에서 던지면 던지는 곳마다 남기고, 레벨은 그 메서드의 의미로 정합니다. 글이 없을 때 조회는 삭제된 글의 예전 주소를 다시 부르는 정상 상황이라 DEBUG, 수정·삭제는 호출한 쪽의 실수라 WARN입니다.

```java
private Post findPublished(String slug) {      // 조회용
    return postRepository.findBySlugAndIsPublishedTrueAndDeletedAtIsNull(slug)
            .orElseThrow(() -> {
                log.debug("[글 없음] slug={}", slug);
                return new PostNotFoundException(slug);
            });
}

private Post findNotDeleted(String slug) {     // 수정·삭제용
    return postRepository.findBySlugAndDeletedAtIsNull(slug)
            .orElseThrow(() -> {
                log.warn("[글 없음] slug={}", slug);
                return new PostNotFoundException(slug);
            });
}
```

3. 성공 로그를 `[한글 동작] key=value` 형식으로 맞춥니다. key는 영어로 써서 grep하기 쉽고, 나중에 JSON 로깅으로 바꿔도 그대로 씁니다. 대괄호는 정규식 문자라 grep할 때는 `grep -F "[글 "`처럼 `-F`를 붙입니다.

```java
log.info("[글 작성] id={} slug={} published={}", saved.getId(), saved.getSlug(), saved.isPublished());
log.info("[글 수정] id={} slug={} published={}", post.getId(), post.getSlug(), post.isPublished());
log.info("[글 삭제] id={} slug={}", post.getId(), post.getSlug());
```

4. `ApiExceptionHandler`에서는 로그를 지우고 응답만 만듭니다. JSON이 깨진 요청만 예외입니다. Spring이 컨트롤러 메서드를 부르기 전에 예외를 던져서 직접 남길 메서드가 없기 때문입니다. 파싱 오류 메시지에는 요청 바디 일부가 섞일 수 있어서 예외 클래스 이름만 남깁니다.

```java
@ExceptionHandler(HttpMessageNotReadableException.class)
public ProblemDetail handleUnreadable(HttpMessageNotReadableException e) {
    // 컨트롤러 전에 Spring이 던져서 여기서만 찍을 수 있다
    log.warn("[요청 바디 오류] cause={}", e.getMostSpecificCause().getClass().getSimpleName());
    return ProblemDetail.forStatusAndDetail(HttpStatus.BAD_REQUEST, "요청 바디를 읽을 수 없습니다 (JSON 형식 확인)");
}
```

5. 검증 실패는 검증하는 메서드에서 필드 이름만 남깁니다. 들어온 값에는 글 본문이 있을 수 있어서 남기지 않습니다.

```java
String fields = violations.stream()
        .map(v -> v.getPropertyPath().toString())
        .sorted()
        .collect(Collectors.joining(","));
log.warn("[요청 검증 실패] fields={}", fields);
throw new ConstraintViolationException(violations);
```

6. 로컬과 운영의 로그 레벨을 프로필로 나눕니다. 운영은 `docker-compose.yml`의 `SPRING_PROFILES_ACTIVE: prod`로 켭니다.

```yaml
# application.yaml
spring:
  profiles:
    default: local          # 프로필을 주지 않으면 local

# application-local.yaml
logging:
  level:
    server: debug

# application-prod.yaml
logging:
  level:
    server: info
```

정리한 레벨 기준은 아래와 같습니다.

| 상황 | 레벨 |
| --- | --- |
| 조회 성공 | 남기지 않음 |
| 조회 404 | DEBUG |
| 글 작성·수정·삭제 성공 | INFO |
| 인증 실패, 검증 실패, 요청 바디 오류, slug 중복, 수정·삭제 대상 없음 | WARN |
| 서버에 API 키 설정이 없음 | ERROR |

## 해결 확인

- 로컬에서 Postman으로 경우마다 요청을 보내 아래 로그가 찍히는 것을 확인했습니다.

| 요청 | 로그 |
| --- | --- |
| 키 없이 DELETE | `WARN server.ApiKeyVerifier : [인증 실패] reason=missing_key` |
| 틀린 키로 PUT | `WARN server.ApiKeyVerifier : [인증 실패] reason=wrong_key` |
| 이미 있는 slug로 POST | `WARN server.PostService : [slug 중복] slug=hello` |
| 없는 slug로 PUT | `WARN server.PostService : [글 없음] slug=nope` |
| title을 비우고 POST | `WARN server.PostController : [요청 검증 실패] fields=title` |
| JSON을 깨뜨리고 POST | `WARN server.exception.ApiExceptionHandler : [요청 바디 오류] cause=...` |
| 정상 수정 | `INFO server.PostService : [글 수정] id=1 slug=hello published=false` |

- 로그의 로거 이름(`ApiKeyVerifier`, `PostService`, `PostController`)만 보고도 어느 파일을 열어야 하는지 알 수 있게 됐습니다.
- 운영 배포 후 `docker logs`에서 시작 로그 `The following 1 profile is active: "prod"`와 실패 요청의 `[인증 실패] reason=...` 형식을 확인했습니다.

## 배운 점

- 로그는 실패를 발견한 곳에서 남겨야 이유까지 남길 수 있다. 예외 핸들러는 결과만 안다.
- 응답 메시지와 로그 메시지는 읽는 사람이 다르다. 한 문자열을 같이 쓰면 둘 다 어색해진다.
- 로그 레벨은 상태 코드가 아니라 의미로 정한다. 같은 404도 조회와 수정은 다르다.
- 필터, MDC, JSON 로깅 같은 도구는 지금 로그 양에 필요할 때 붙인다. 필요 없으면 이유를 기록해 두고 미룬다.
