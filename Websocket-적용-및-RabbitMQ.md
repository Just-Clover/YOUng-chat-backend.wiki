## 1. 📍WebSocket 도입
### 1-1. 도입 배경
> 실시간 채팅을 위한 HTTP-Polling, HTTP-Long Polling 방식과 Websocket 비교
#### a. HTTP-Polling
- `HTTP-Polling`은 어떤 상태에 있는지 일정 시간 간격으로 지속적으로 체크하는 전송 제어 방식임
- `HTTP`는 기본적으로 클라이언트가 보낸 요청에 대해 서버가 응답을 마치면 연결을 끊는 **비연결성**의 성질을 띠며, 단방향 통신임
- 또한, 클라이언트에게 요청을 받기 전까지 먼저 응답할 수 없음
- `HTTP-Polling`을 채팅 서비스에 적용하면, 클라이언트는 새로운 메시지가 오지 않았음에도 이를 확인하기 위해 일정 간격 마다 지속적으로 서버에 요청을 보냄
- 이에 따라 실시간성을 높이기 위해서는 클라이언트의 요청 간격이 줄어들어야 함
- 뿐만 아니라, 통신할 때마다 많은 양의 메타 데이터를 필요로 하기 때문에 서버의 부하가 증가함

#### b. HTTP-Long Polling
- 앞서 언급한 Polling 방식과 다르게 일정 시간 간격마다 요청을 보내는 것이 아닌, 요청을 보낸 뒤 서버에서 `time-out` 될 때까지 일정 시간을 기다림
- `time-out` 전 서버가 응답하면 클라이언트는 응답을 받은 뒤 요청을 보내는 방식임
- 하지만, 채팅 서비스에 적용한다면 많은 사용자의 채팅 입력으로 인한 데이터의 잦은 변동으로 여전히 많은 양의 요청을 보내야 함
- 결과적으로, 적어도 우리 서비스 내에서 만큼은 `HTTP-Polling` 방식과 큰 차이가 없음

#### c. WebSocket
- `WebSocket`은 양방향 연결을 위한 프로토콜을 HTTP 내에서 별도로 정의한 연결부이자, TCP 기반에서 작동하는 프로토콜의 일종
- OSI 7계층 중 `Application Layer`에 속하며, HTTP 포트(80, ws)과 HTTPS 포트(443, wws) 위에 동작하여 추가로 방화벽을 열지 않아도 됨
- 서버와 클라이언트 간의 `Socket Connection`을 유지해서 양방향 통신, 데이터 전송 가능
- `WebSocket`은 `HandShacke`시 `HTTP`를 사용하지만 이후 통신은 `WebSocket`의 프로토콜로 이뤄짐
- 또한, `Header`가 작아 `OverHead`가 훨씬 적음

---

### 1-2. 의견 조율
> HTTP-Polling과 WebSocket 방식의 성능 테스트를 각각 진행한 후 장단점 비교
- 서비스 Scope를 작게 하여 두 개의 기술을 모두 접목해 이 둘의 차이점을 알아보고자 함

#### a. WebSocket
```http request
GET /stomp
Host: localhost:8080 
Origin: http://localhost:5173
Connection: Upgrade
Upgrade: websocket
Sec-WebSocket-Key: ******
Sec-WebSocket-Version: 13
```
- **장점**
  - 하나의 `HTTP` 접속으로 양방향 메시지를 자유롭게 주고 받을 수 있음
- **단점**
  - `Stateoless`를 지향하는 일반 `HTTP`와는 다르게 `Statueful`한 성격을 가짐
  - 연결을 유지해야 하기 때문에 부하가 발생할 수 있음
  - 비정상적으로 연결이 끊어졌을 때 대응 필요

#### b. HTTP-Polling
```java
@Transactional(readOnly = true)
public ChatRoomDetailGetRes getDetailChatRoom(Long chatRoomId, User user) {
  isChatRoomMember(chatRoomId, user.getId());     // 채팅방에 존재하는 사용자 인지 Check
  ChatRoom chatRoom = findById(chatRoomId);

  List<ChatRes> chatList = chatRepository.findAllByChatRoom_Id(chatRoomId)  // 해당 채팅방 내에 있는 채팅을 모두 가져옴
      .orElseThrow(() -> new GlobalException(NOT_FOUND_CHAT))
      .stream()
      .map(ChatRes::to)
      .toList();

  return ChatRoomDetailGetRes.builder()
      .title(chatRoom.getTitle())
      .chatResList(chatList)
      .build();
}
```
- **장점**
  - 기본 Spring `CRUD` 개념으로 구현 가능하여 구현 난이도가 낮음
- **단점**
  - 요청 간격이 줄어들수록 서버 부하 증가
  - 요청 간격이 늘어나면 실시간성이라고 보기 어려움
  - 매초마다 Query 요청이 실행되는 것을 확인할 수 있음
![간단한polling형식으로_구현했을_때](https://github.com/Just-Clover/YOUng-chat-backend/assets/109781694/152336c6-45e7-4990-85bb-70663e199fba)

### 1-3. 의견 결정
> WebSocket 도입 결정
- `HTTP-Polling` 방식으로 채팅 서비스를 구현했을 경우 서버 부하가 기하급수적으로 증가할 것으로 판단
- DB에 지속적으로 `Query`를 요청하는 것 또한 DB 부하를 증가시킬 것으로 판단
- `HTTP` 요청보다 비교적 가벼운 `WebSocket` 방식을 채택
- 또한 실시간의 특징을 더욱 더 잘 녹여낼 수 있다는 장점이 있음

### 1-4. STOMP
- `WebSocket`만 사용했을 때는 직접 세션을 관리해서 해당 세션으로 채팅 데이터를 전송해야 함
- `STOMP`를 사용함으로써 pub/sub 구조로 간단하게 메시지를 선택적으로 수신 가능

## 2. 🐰RabbitMQ 도입
### 2-1. 도입 배경
> WebSocket 사용 시 In Memory Message Broker 이슈 발생
- `STOMP` 프로토콜은 `Message Broker`를 필요로 함
- `SpringBoot`는 기본적으로 `In Memory Message Broker`를 제공하고, 아무 설정 없이 Spring 환경에서
`STOMP` 프로토콜을 사용하면 `In Memory Message Broker`를 사용하게 됨

#### In Memory Message Broker의 단점
- 세션을 수용할 수 있는 크기가 제한적임
- 장애 발생 시 메시지가 유실될 가능성이 높음
- 따로 모니터링 하는 것이 불편함
- ❗**여러 대의 서버를 사용할 경우, 데이터 정합성 문제 발생**
  - `STOMP`는 각 서버에 내장되어 있음
  - A가 1번 서버에 접속하고 B가 2번 서버에 접속하면 `STOMP` 연결 자체가 다른 서버에 존재
  - 채팅 서비스가 애초에 이뤄질 수 없음

#### 결론
- `External Message Broker`를 도입해서 다른 서버에 접속하더라도 `STOMP` 연결이 이뤄지도록 해야 함
### 2-2. 의견 조율
> 어떤 External Message Broker를 사용할 것인가?
#### a. Kafka
- 많은 데이터 전송과 최대 처리량을 유지하기 때문에 대량 데이터 스트리밍에 적합
- 대용량 실시간 로그 처리에 특화되어 있으며, 단순한 메시지 헤더를 지닌 `TCP` 기반의 프로토콜 사용으로
`Overhead` 감소
- 분산 시스템으로 인해 분산 및 복제 구성에 장점을 가지고 있으며, 이로 인해 노드 장애에 대한 대응성을 가지고 있음

#### b. ActiveMQ
- 효율적이고 사용하기 쉬운 오픈 소스로 사용 용이성이 높음
- 다양한 언어와 프로토콜을 지원함
- 자바로 만든 오픈소스 메시지 브로커
- 메시지 우선 순위, 일정 관리, 재전송 정책 등을 통해 메시지 처리 및 전달을 세밀하게 제어 가능

#### c. RabbitMQ
- 빠르고 쉽게 구성할 수 있으며 직관적
- 고성능을 목표로 `AMQP` 프로토콜을 사용하여 개발된 MQ 로 Erlang OTP 기반으로 개발
- 신뢰성, 유연한 라우팅, 관리 UI의 편리성
- 실시간 모니터링이 용이하고 다양한 언어 및 OS 지원, `RabbitMQ` 서버간 클러스터링 가능
- 지연 시간을 위해 설계되어, 거의 실시간 처리 가능

### 2-3. 의견 결정
> RabbitMQ 도입
- 단기 프로젝트이기 때문에 진입 장벽이 가장 낮다고 판단된 `RabbitMQ`를 채택
- 또한 `Spring`과의 높은 호환성을 가져 프로젝트와 가장 부합하다고 판단
- 사용자에게 보다 편리한 서비스를 제공하고 싶기 때문에 지연 시간을 위해 설계되어서, 실시간에 가까운 서비스 제공 가능
- 여러 대의 서버를 사용할 경우 데이터 정합성 문제 발생할 수 있음
  - `EC2`에 `RabbitMQ`를 단일 인스턴스로 따로 띄우기로 결정함
