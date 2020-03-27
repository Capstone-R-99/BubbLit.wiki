1. git clone하기, 후 npm install 과 mix deps.get 을 통해 라이브러리를 다운받기.

* bubbleling 폴더 안에 모든 소스 파일이 다 있음. 문서류 같은 경우 따로 레포지토리를 파서 거기서 관리하도록 할 것.

* 재미없는 사실 :

![image](https://user-images.githubusercontent.com/11948404/77764184-8ef80d80-707f-11ea-852a-05f0e3cb6737.png)

package.json에 다음과 같이 라이브러리들이 표시되는데, file:로 표시된 경로는 라이브러리를 참조하는 경로가 아니라, 라이브러리를 설치해 오는 source임. 즉, deps 폴더에 저 라이브러리들이 이미 있어도, 따로 npm install로 설치하지 않으면 컴파일할 때 에러가 남. node_moudules 폴더엔 없으니까... 이건 초기 세팅하는 나만 겪은 거고 clone하는 사람들은 이 문제 겪을 일 없을 거임.

2. config 폴더에서 dev.secret.exs / prod.secret.exs / test.secret.exs 파일 각각 만들고 DB 정보 입력하기.
참고로 기존에 연습한 파일에서 가져오는 건 좋은데, 이 부분은 바꿔야 함. 체크할 것!

![image](https://user-images.githubusercontent.com/11948404/77761392-50f8ea80-707b-11ea-82cb-5f02de10e6be.png)

* 굉장히 놀라운 사실 : 7번 라인의 마지막에 ,가 원래는 문법 오류인데, 나는 DB를 수동으로 생성해서 이 오류를 지금까지 인지 못함. ㅎㅎ..

아무튼 `mix ecto.migrate` 를 통해 DB를 자동으로 생성한다.


3. 실행하기
Hello react! 가 뜨면 성공.
여러분들이 할 만한 삽질은 내가 다 했음.
폴더 이름이 bubblechat에서 bubbleling으로 바뀌었으니까 기존 코드 가져올 때 유의할 것. 새 술은 새 부대에 담자.

