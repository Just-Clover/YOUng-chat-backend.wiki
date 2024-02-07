## 1. 도입 배경
- 이전엔 채팅목록을 요청할 때 데이터를 한꺼번에 불러오도록 처리를 하려함
````java
    @Transactional(readOnly = true)
    public ChatRoomDetailGetRes getDetailChatRoom(Long chatRoomId, User user) {
        isChatRoomMember(chatRoomId, user.getId());

        List<ChatRes> chatList = chatRepository.findAllByChatRoom_Id(chatRoomId)
            .orElseThrow(() -> new GlobalException(NOT_FOUND_CHAT))
            .stream()
            .map(ChatRes::to)
            .toList();

        ChatRoom chatRoom = findById(chatRoomId);

        return ChatRoomDetailGetRes.builder()
            .title(chatRoom.getTitle())
            .chatResList(chatList)
            .build();
    }
````
- 데이터가 얼마 없을 때는 상관없지만, 
- 채팅방에 쌓이는 메세지가 증가함에 따라 한번에 로딩하는 수가 많아져 읽어올 데이터가 증가하게됨.
- 사용자가 늘어났을 경우 성능저하를 고려하여 페이징 처리를 하기로 함

## 2. 의견 조율

> **2-1. 페이지 네이션이란?** 
- 한정된 네트워크 자원을 효율적으로 활용하기 위해 특정한 정렬 기준에 따라 데이터를 분할하여 가져오는 것
  * **오프셋 기반 페이지네이션 (Offset-based Pagination)**
    * DB의 offset쿼리를 사용하여 ‘페이지’ 단위로 구분하여 요청/응답
  * **커서 기반 페이지네이션 (Cursor-based Pagination)**
    * Cursor 개념을 사용하여 사용자에게 응답해준 마지막 데이터 기준으로 다음 n개 요청/응답


> **2-2. 결과적으로 우리 팀이 커서 기반 페이지네이션을 도입한 이유** 
- 실시간 채팅의 경우 잦은 수정, 생성, 삭제가 반복되기에 OFFSET 기반으로 페이징할 경우 중복 데이터처리가 발생할 우려가있다.
    ```
    ex) Offset 적용시 첫번째 페이지에 1번 ~ 20번 채팅 목록 20개를 띄어줌
        그 사이 사용자가 새로운 채팅을 5개를 추가
        다음 두번째 페이지를 요청할 때 20번째 ~ 40번째 중 처음 5개는 이전 첫번째 데이터와 중복되는 문제가 발생
    ```
 - OFFSET 쿼리의 퍼포먼스 이슈
   - 극단적으로 10억 번째의 페이지에 있는 값을 찾고 싶다면 OFFSET에 매우 큰 숫자가 입력됨
   - 정렬 기준에 대해 해당 row가 몇 번째 순서인지 알지 못하므로 OFFSET 값을 지정하여 쿼리를 한다 했을 때,
     지정된 OFFSET까지 모두 만들어 놓은 후 지정된 갯수를 순회하여 비효율적인 문제가 발생함.

> **2-3. 페이지네이션의 반환 값 고민**
- `List`로 반환할지 / `Slice`로 반환할지 / `Page`로 반환할지에 대해 고민함
- `채팅방 상세조회`의 경우 정렬방향이 고정되어있어 상관 없지만 `채팅방 목록조회`는 정렬방향이 바뀔수도 있어 
- 추후 동적 페이징 처리를 위해 `Pageable`값을 담을 수 있는 `Slice`랑 `Page` 중에서 선택

* Page와 Slice의 차이

|Page | slice                                                                                          |
|---|------------------------------------------------------------------------------------------------|
|- `Page`는 `Slice`의 인터페이스를 상속</br> - 총페이지 수와 전체 요소개수를 추가로 담고있어, 전체를 카운트하는 count쿼리가 나감</br> - 프론트에서 페이지 네비게이션을 사용할 때 쓰기 적합| - 다음 Slice가 사용 가능한지 여부를 알고있다. </br>- 무한 스크롤 및 대용량 데이터를 다룰 때는 count Query가 추가로 나가지 않는 Slice가 적합 |  

_+) 이후 `SliceImpl`을 상속한 `RestSlice` 사용하여 필요한 데이터만 반환하도록 변경_

> **2-4. 적용된 코드**
```java
    @Transactional(readOnly = true)
    public ChatRoomPaginationDetailGetRes getPaginationDetailChatRoom(Long chatRoomId,
        Long lastChatId,
        User user) {
        isChatRoomMember(chatRoomId, user.getId());       
        ChatRoom chatRoom = findById(chatRoomId);
    
        Slice<ChatRes> chatResList =
            chatRepository.findChatsByChatRoomId(chatRoomId, lastChatId, LIMIT_SIZE);  // 10개
    
        return ChatRoomPaginationDetailGetRes.builder()
            .title(chatRoom.getTitle())
            .chatResList(chatResList)
            .build();
    }
```


## 3. 검증을 위한 부하 테스트 진행
- 동시 사용자 **1000명**을 가정하고, 채팅의 개수는 **2000개**로 생성하여 부하 테스트 진행
### 3-1. 페이징 처리 전 
> - 평균 속도 : `6280ms`
> - TPS(초당 데이터 처리량) : `49.3/sec`

![페이징 처리 전](https://github.com/Just-Clover/YOUng-chat-backend/assets/73452223/4d33a8ff-29d5-45d7-b797-c8d7efa5d734)

### 3-2. QueryDSL 기반 페이징 처리 후
> - 평균 속도 : `1245ms`
> - TPS(초당 데이터 처리량) : `189.7/sec`

![페이징 처리 후](https://github.com/Just-Clover/YOUng-chat-backend/assets/73452223/6edac91a-f4c8-4a9e-8752-c016dac4840f)

### 3-3. 결과
>- 평균 속도 → 약 **500%** 성능 개선
>- TPS → 약 **380%** 성능 개선


## 4. 커서 기반 페이징 처리 내부 로직 개선

### 4-1. Collections.reverse()

- 기존 로직은 커서 페이징 된 데이터를 역순으로 다시 정렬하여 반환하도록 되어있었다.
- 하지만 이 로직은 쿼리를 더 날려 성능을 저하시킨다 판단하여 
- Front에서 데이터를 역순으로 순회하는 방식으로 성능을 개선하였다.

```java
[Collections Class]
-----------------------------------------------------------------------------
public class Collections {

		public static void reverse(List<?> list) {
		    int size = list.size();
		    if (size < REVERSE_THRESHOLD || list instanceof RandomAccess) {
		        for (int i=0, mid=size>>1, j=size-1; i<mid; i++, j--)
		            swap(list, i, j);
		    } else {
		        // instead of using a raw type here, it's possible to capture
		        // the wildcard but it will require a call to a supplementary
		        // private method
		        ListIterator fwd = list.listIterator();
		        ListIterator rev = list.listIterator(size);
		        for (int i=0, mid=list.size()>>1; i<mid; i++) {
		            Object tmp = fwd.next();
		            fwd.set(rev.previous());
		            rev.set(tmp);
		        }
		    }
		}
		
		
		public static void swap(List<?> list, int i, int j) {
		      // instead of using a raw type here, it's possible to capture
		      // the wildcard but it will require a call to a supplementary
		      // private method
		      final List l = list;
		      l.set(i, l.set(j, l.get(i)));
		}
}
```

```java
private List<ChatRes> queryChats(Long chatRoomId, Long lastChatId, int limitSize) {
    QChat chat = QChat.chat;
    QUser user = QUser.user;
    BooleanExpression queryCondition = createQueryCondition(chat, chatRoomId, lastChatId);

    List<ChatRes> chats = queryFactory
        .select(Projections.constructor(
            ChatRes.class,
            chat.id,
            user.id,
            user.username,
            user.profileImage,
            chat.message,
            chat.isDeleted,
            chat.createdAt))
        .from(chat)
        .leftJoin(chat.sender, user)
        .where(queryCondition)
        .orderBy(chat.id.desc())
        .limit(limitSize + 1)
        .fetch();

    Collections.reverse(chats);      // <- ( 개선할 부분 )

    return chats;
}
```

### 4-2. Collections.reverse()  X
`Front`에서 반환된 `List` 데이터를 역순으로 조회하도록 처리

```java
private List<ChatRes> queryChats(Long chatRoomId, Long lastChatId, int limitSize) {
    QChat chat = QChat.chat;
    QUser user = QUser.user;
    BooleanExpression queryCondition = createQueryCondition(chat, chatRoomId, lastChatId);

    List<ChatRes> chats = queryFactory
        .select(Projections.constructor(
            ChatRes.class,
            chat.id,
            user.id,
            user.username,
            user.profileImage,
            chat.message,
            chat.isDeleted,
            chat.createdAt))
        .from(chat)
        .leftJoin(chat.sender, user)
        .where(queryCondition)
        .orderBy(chat.id.desc())
        .limit(limitSize + 1)
        .fetch();

    return chats;
}
```

### 4-3. 성능 테스트
조회 데이터 (채팅의 개수) 2000개로 성능테스트

#### ✅ 개선 전
> - **평균 속도** `1176ms`
> - **TPS(초당 데이터 처리량)** `400.5/sec`

![페이징 성능 개선 전](https://github.com/Just-Clover/YOUng-chat-backend/assets/73452223/e9347272-011e-4ce2-b6f8-82146ba2297b)


#### ✅ 개선 후
>-  **평균 속도** `650ms`
>- **TPS(초당 데이터 처리량)** `431.7/sec`

![페이징개선처리후](https://github.com/Just-Clover/YOUng-chat-backend/assets/73452223/195e7bb5-5b8f-4f9f-b189-5ec124dcdc24)

#### ✅ 결과

> - **평균 속도 → 약 190% 성능 개선**
> - **TPS → 약 10% 성능 개선**
