## 💬 socket.io로 방마다 채팅을 할 수 있게 만들기

### 1. **방마다 채팅이 따로 존재해야 했다.**

우리 협업돼지의 주요 개념 중 하나가 '방'이다. 여러개의 협업 방을 만들 수 있고, 그 방마다 대시보드, 문서, 칸반, 타임라인(캘린더)를 제공한다.
당연히 채팅도 방마다 따로 제공되어야 했다.

다행히도 socket.io에서 room이라는 개념이 있어, 어떤 협업 방에 들어갈 때마다 roomId, userId와 같은 정보를 서버로 보내서 해당 roomId에 user가 참여하는 방식으로 구현할 수 있었다.

<br />

### **2. 코드를 어디다 놓아야 하는 걸까.**

api는 쓰는 곳에서 사용하면 된다.
그래서 socket 코드도 처음에는 협업 방 코드 안에 두었다.

그랬더니 **방에 들어갈 때마다 connect를 하고 나올 때마다 disconnect**를 했다.
이건 아니라는 생각이 들어서 connect, disconnect는 가장 상위 컴포넌트인 `App.js`로 옮겼다.

그리고 각 room에 join하고 leave하는 이벤트를 명확하게 설정했더니 일단 socket은 이어졌다.

그 다음은 **방에 왔다갔다 하는 만큼 배수로 event가 발생했다**는 것이다.

재현해보면 다음과 같다.

> 아무 방에 다섯 번 들어갔다 나왔다를 반복한다. (매번 방이 바뀌어도 상관 없다.)여섯 번째로 아무 방에 들어가서 채팅창을 연다.'안녕하세요'라고 입력하고 제출한다.'안녕하세요'가 여섯 번 나타난다.DB에 '안녕하세요'는 한 번만 있다.

이해를 할 수가 없었다.
대체 왜...?

이유는 room에 join하는 횟수만큼 메시지를 받아보고 있었기 때문이다.

```jsx
export const subscribeToChat = (cb) => {
  if (!socket) return;
  socket.on("message", (data) => {
    return cb(null, data);
  });
};
```

이런 함수가 있다.
서버에서 "message"라는 key로 나에게 정보를 보내주므로 그걸 받아보기 위한 함수다.

이 key는 사실 하나의 room에 종속되는 것이 아니라 socket 전역적으로 약속한 key다.

그런데 message를 구독하는 함수를 room 안에 들어갈 때마다 실행하도록 코드를 만들었으니, 누가 메세지 하나라도 치면 n번 보이는 것이 당연한 일이었다.

이 역시 `App.js`로 옮겨서 딱 한 번만 구독하도록 만들어서 해결했다.

<br />

### **3.그런데 왜 정보를 자꾸 새로 불러올까**

방 목록에서 방으로 들어가면 해당 socket room으로 연결됨과 동시에 그 room의 기존 메시지들을 받아오도록 되어있다.

> 그런데 왜 이 값을 자꾸 두 번씩 가져오는 걸까?
기존 메시지들이 n번 렌더되는 이유가 뭘까

아마 부모 컴포넌트에서 렌더가 여러번 되어서가 아닐까 싶었다.

하지만 이 복잡한 워크스페이스 안에서 무엇을 해야 이 채팅창에 렌더를 덜 할 수 있을지 도무지 생각이 나지 않았다.

그 후 해결방법.

```jsx
  useEffect(() => {
    getMessages((err, data) => {
      if (err) {
        console.log(err);
        return;
      }
      if (prevRoomId !== roomId) {
        dispatch(setPrevRoomId(roomId));
        dispatch(loadMessages(data));
        return;
      }
    });
  }, [prevRoomId, roomId, dispatch]);

```

roomId가 기존 roomId와 같을 때는 더 불러오지 말라고 설정했다.

추가적으로 리덕스 모듈에서도 로드된 기존 채팅들을 배열에 추가하지말고 바꿔넣으라는 코드로 변경했다.

```jsx
[LOAD_MESSAGES]: (state, action) =>
  produce(state, (draft) => {
    draft.messages = action.payload.messages;
  }),

```

<br />

### **4. 채팅이 된다.**

<img src="https://images.velog.io/images/hwiyu25/post/cb322dd6-25ee-41f1-b4e1-2ffd5d1283c3/socket.PNG" width="500px" />

처음 네트워크탭에서 이걸 봤을 때의 희열이 잊히지 않는다.
더 이상 서버에서 뭘 가져오는 것에 놀랍지도 신기하지도 않았는데, socket은 또 다른 영역이었다.
내가 request를 보내지 않아도 서버가 말을 걸어 준다.
얼마나 성공적인지는 모르겠지만 일단은 아주 새로운 것을 해냈다는 기쁨이 크다.