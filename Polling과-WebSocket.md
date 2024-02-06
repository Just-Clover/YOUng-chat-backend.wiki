> **도입 배경**
>
- 채팅 서비스의 통신 방식으로
  [HTTP-Polling, Websocket] 두 가지를
- 또한, WebSocket 사용시
  STOMP InMemory 문제 발생

> **의견 조율**
>
- 서비스의 Scope를 작게 하여 두 개의 기술을
  모두 접목해 이 둘의 차이점을 알아보고자 함
- WebSocket 사용시 외부 메시지 브로커를 사용하기로 결정
    - 후보는 RabbitMQ, ActiveMQ, Kafka

> **의견 결정**
>
- 외부 메시지 브로커로 RabbitMQ를 사용하기로 결정
    - 문제 발생 시 재시도가 가능하며, 대량의 세션 수용 가능
    - 빠르게 구성이 가능하며, 모니터링에 용이
- 여러 대의 서버를 사용할 경우 데이터 정합성에 문제 발생
    - EC2에 RabbitMQ를 따로 띄우기로 결정