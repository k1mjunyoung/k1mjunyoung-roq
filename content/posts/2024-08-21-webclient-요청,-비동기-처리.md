---
title: "WebClient 요청, 비동기 처리"
description: "block()으로 재시도하던 웹훅 전송 코드를 WebClient 비동기 처리와 비교"
date: 2024-08-21
link: "/기술/spring/webclient-요청,-비동기-처리/"
---

내 코드

```java
public void sendWebhook(String transactionid, String rejectNum, String receiveNum) {
        boolean isSuccessed = false;

        for (int i = 0; i < 3; i++) {
            try {
                Object webhookResponse = webClientProxyUtils.getWebClient(TimeoutType.MS_2000)
                        .post()
                        .uri(webhookUrl)
                        .contentType(MediaType.APPLICATION_JSON)
                        .accept(MediaType.ALL)
                        .body(BodyInserters.fromValue(webhookRequest)
                        )
                        .retrieve()
                        .bodyToMono(Object.class)
                        .block();
                isSuccessed = true;
                break;
            } catch (Exception e) {
            }
        }

        if (!isSuccessed)
            ~~~
    }
```

가이드

```java
public void sendWebhook1(String transactionid, String rejectNum, String receiveNum) {
        webClientProxyUtils.getWebClient(TimeoutType.MS_2000)
                .post()
                .uri(webhookUrl)
                .contentType(MediaType.APPLICATION_JSON)
                .accept(MediaType.ALL)
                .body(BodyInserters.fromValue(webhookRequest))
                .retrieve()
                .bodyToMono(Object.class)
                .retry(3)
                .doOnSuccess(response -> ~~~)
                .doOnError(e -> ~~~)
                .subscribe(
                        response -> ~~~),
                        error -> ~~~)
                );
    }
```

## **WebClient**

`.retrieve()` 응답을 ResponseEntity로 받아 디코딩

`.bodyToMono()` 역직렬화

`.retry()` 재시도할 횟수

`.doOnSuccess()` 성공 시 처리

`.doOnError()` 실패 시 처리

`.subcribe()` 비동기 처리
