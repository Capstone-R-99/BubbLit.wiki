### 들어가기 전에

[Phoenix 프레임워크(Elixir) 공식 문서](https://hexdocs.pm/phoenix/Phoenix.html#content)

[Phoenix.js 공식 문서 (Javascript)](https://hexdocs.pm/phoenix/js/#phoenix)

일단 피닉스 프레임워크 자체가 자료가 절망적으로 적다.
다행인 점은 공식 문서들이 예시도 있고 꽤 정리가 잘 되어 있는 편이다.
특히 phoenix.js는 거의 문서만 보고 코딩해야 할 것 같고, 그래서 일단 문서에서 필요해 보이는 부분들만 정리해 봤다.

![image](https://user-images.githubusercontent.com/11948404/78507453-071aad80-77bb-11ea-814c-36948589e600.png)

물론 급하면 그냥 원본 파일 까보면 됨. socket.js 가서 Socket에 마우스 커서 대고 정의 보기(VScode 기준 F12) 누르면 이렇게 원본 파일 볼 수 있는데, 타입스크립트니까 알아서...

---------------------------

### 채널 객체

```javascript
import socket from './socket'

let channelName = "임의의 이름"
let channel = socket.channel(channelName, {})
```

 이러한 방식으로 채널을 만들 수 있다. 채널을 생성할때 들어가는 파라미터는 3개인데,

```javascript
channel(topic: string, params: (Object | function), socket: Socket)
```

* topic: room:lobby 식으로 만들던 그 토픽이 맞다.

* params: 여기다가 방에 대한 설정(인원수 제한, 작성자) 등에 대한 값을 object 형태(아마 json 형태가 가장 적절할 것)나 function 형태로 넣는 식으로 활용할 수 있을 것이다.

* socket: 여기는 지금까지 안 썼고, 앞으로도 웬만하면 안 써도 될 것이다. socket.js에서

`let socket = new Socket("/socket", { params: { token: window.userToken } })`

로 정의를 했고, 여기서 new Socket으로 정의한 객체가 세 번째 파라미터로 기본값으로 들어간다.
즉 세번쨰 파라미터는 쓸 일 없을 것이다.



### 채널 입장과 퇴장

```javascript
channel.join().receive("ok", () => alert("join!"))
channel.leave().receive("ok", () => alert("left!"))
```

말 그대로 채널 입장과 퇴장이다. join()이나 leave()를 통해 Push라는 형태의 객체를 반환한다.
이 Push라는 객체가 인스턴스 메소드로 resend, send, receive라는 메소드를 가지고 있다.
위에서는 receive 메소드를 사용했다.
참고로, join()을 실행했을 시 Push 객체는 아래와 같이 생겼으며 join()을 실행한 후 반환받은 객체이다. 

![image](https://user-images.githubusercontent.com/11948404/78507996-9e353480-77be-11ea-8248-575c4d421273.png)

Push라는 객체 이름을 봐도 그렇고, 범용적으로 쓰는 객체로 추정된다.
그래서 일단 resend, send는 지금 단계에선 어떻게 써야할 지 감도 안 잡히고 receive만 쓰면 될 것 같다.

`receive(status: any, callback: any)`

receive는 다음과 같은 파라미터를 받는데, status는 "ok" "error" "timeout" 등이 있다. 
status에 따라 콜백 함수를 달리하여 상황에 맞게 코딩하면 된다.


### 채널 구독과 구독 끊기

```javascript
const ref1 = channel.on("new_msg")
const ref2 = channel.on("new_msg2", state => {
    presences = Presence.syncState(presences, state)
    console.log(presences)
})
channel.off("new_msg", ref1)
```

 channel.on을 통해 구독을 시작하는 동시에 채널 ID를 반환받는다. 즉, 위에서 ref1, ref2는 채널 ID이다.
이 값을 저장해서 유용하게 쓸 수 있을 것이다. channel.off()에서도 채널을 지정할 수 있다.

`channel.off("new_msg")` 와 같이 두 번째 파라미터를 비워 둔다면, 모든 채널에서 "new_msg" 형태의 이벤트를 무시한다.

### 이외에도...

onMessage, onClose 등등의 후크를 오버라이딩 한다는데 무슨 소리인지 잘 모르겠다. 일단 당장은 쓸 일 없는거 같으니 나중에...