<br>

## 1. 닉네임을 통한 인증 대신 session 을 통한 인증방식 변경

- 하나의 브라우저에서는 한번만 플레이 할 수 있도록 제한을 두려고 함 -> 기존의 닉네임을 이용한 인증 방식을 변경해야했음

- session 인증을 사용하여 세션이 발급된 경우에는 계속 그 session 으로 플레이하게 만들었다. 

- /api/user 로 요청을 보내면 session 이 존재하는 경우 그대로 플레이 가능, 없는 경우 session 을 발급

- 위의 /api/user 를 제외한 요청이 들어오면 먼저 interceptor 를 통해 sessionId 를 확인한다. sessionId 가 없는 경우 403 응답

<br>

## 2. Interceptor 계층에서의 Exception 에 대한 고민

- 현재 RestControllerAdvice 를 통해 controller 하위 계층에서 발생한 exception 들을 한번에 처리하고 있다.

- 하지만 Interceptor , filter 등에서 발생한 exception 은 restControllerAdvice 에서 exceptionResolving 이 되지 않는다. 그래서 맨 처음 interceptor 에서 sessionId 가 없는 경우 throws new IllegalStateException 을 던졌을 때, 이 exception 이 WAS 까지 전파되어 500 에러로 바뀌어서 나타났다. 

- Interceptor 에서 발생한 exception 을 RequestDispatcher 를 사용하여 /error 로 forward 하여 처리할까 고민해보았지만, 에러코드를 던져주는 것으로 충분하지 않을까 라는 생각에 일단 response status 를 403 으로 던져주는 것으로 구현했다. 이후 FE 와의 논의를 통해 더 결정해봐야겠다. 위 사항때문에 403 에 대해서만 정해진 body 를 주지 못하고 error code 만 담아서 넘겨주고 있는 상태이다.

<br>

## 3. 개선해야할 점

- 심문 과정에서 네트워크 끊길 시에 대한 채팅 , 심문횟수에 대한 처리
- 시크릿 탭은,,,, 일단 놔두자

