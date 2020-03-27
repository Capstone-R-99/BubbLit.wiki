## Writer : @pula39

DB관련 작업은 다음이 동시에 이루어져야 한다.

1. DB 스키마를 정의한다.
2. Migration 코드를 만든다.
3. mix ecto.migrate 하라고 한다. (사실 풀 땡긴 다음엔 매번 하는게 좋다.)

## DB 테이블을 새로 만들래요!
피닉스의 기능을 쓴다.
```elixir
mix phx.gen.context {Context 모듈 이름} {Scheme 모듈 이름} {Scheme 이름} {칼럼이름}:{칼럼값}
```
다음은 예시
```elixir
mix phx.gen.context Test Record records id:integer winner:string
```

Context 모듈 이름, Scheme 모듈 이름은 적당히 정하면 되는데, 보통 Scheme가 `***s` 로 끝나면 Scheme 모듈 이름은 `***` 이다.
Context는 큰 범위, 스키마는 그 안. (예를 들어 Context가 Contacts 라고 하면, Scheme는 Students, Professors, Clerks, Staffs 등...?)

그러면 잘 만들어진다.
이걸 하면?
```elixir
mix phx.gen.context Test Record records id:integer winner:string
```
이만큼 나온다.
```
C:\Users\ano\Documents\Capston202001\bubblechat\lib\bubblechat\test.ex
C:\Users\ano\Documents\Capston202001\bubblechat\lib\bubblechat\test\record.ex
C:\Users\ano\Documents\Capston202001\bubblechat\priv\repo\migrations\20200315204014_create_records.exs
C:\Users\ano\Documents\Capston202001\bubblechat\test\bubblechat\test_test.exs
```
## DB 테이블을 변경할래요!
다음 명령어로 템플릿을 만든다.
```elixir
mix ecto.gen.migration {뭐하는지}
```
{뭐하는지}는 막 써도 되는데, 보통 `{crud}_{어디테이블}_{뭐를}` 이런식으로 쓴다

다음은예시
```
add_records_table_timestamp_column
delete_records_table_timestamp_column
```
핵심은 뭐하는지 알아먹게 이름을 작성하면 되는 것이다.

뭐가 되는지는 참고자료의 `Migration functions`를 보도록 하자.

### 그래도 모르겠어요!
물어보자.
다음은 기억해두자.
`우리가 워크 벤치를 직접 조작할 일은 거의 없다`

### 참고
치트시트
https://devhints.io/phoenix-migrations