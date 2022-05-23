```
리덕스에 대한 나의 생각
react 는 결국 한 페이지 
태그안에 태그안에 태그로 구성되어있는데 
프롭이 상위컴포넌트에서 하위컴포넌트로 내려올 수 밖에 이유는 
Scope 변수의 영역 때문인데
하위컴포넌트 변수의 값이 하위 컴포넌트 밖에 상위컴포넌트에는 존재할 수 없기 때문에, 범위가 닿지 않기 때문에 
프롭스는 위에서 아래로 내려오는 것 

그래서 redux 는 전역 페이지인 _app에 최상위로 감싸준다 
그걸 하나의 index.hmtl 에 공유 함으로써 Scope가 가장 밖에 위치하므로 전역에서 쓸 수 있는 것이다.

리덕스는 단순히 리덕스만 쓸수도있고 리덕스와 리덕스-사가와 동시에 동기 비동기 통신을 진행 할 수 있다. 
사가의 작동원리는 리덕스 요청 함수를 소환 시킴과 동시에 연쇄적으로 사가함수도 실행시킨다.
사가 함수 안에는 비동기 함수도 들어있다.  
비동기 사가 함수가 실행이 되면 비동기 호출의 결과값이 성공 or 실패가 나오는데
그 성공한 값을 리덕스에 다시 저장시킨다 . 
그래서 사가에서는 항상 요청, 성공, 실패로 나눈 이유가 promise처럼 비동기 값이 그렇게 나뉘기 때문이다.
(하지만 요청,성공만 설정해도 잘 작동하긴 하지만 reudx-devtools에서 확인하기위해 실패 reducer도 설정한다)

개발환경에서 미들웨어로 사가미들웨어가 걸려져 있다고 해서 반드시 사가함수를 사용할 필요가 없다 
단순 리덕스를 사용하면 action 값안에 payload가 존재하는데 이 값이 바로 
내가 리덕스에 저장할 값인데 보통 payload에는 비동기 통신의 결과값을 저장 시킴으로써 
그 결과를 리덕스에 저장한다 .

리덕스 퍼시스트는 내가 만든 리듀서를 persist와 합친다 
그 값을 스토어의 리듀서 값으로 설정한다 
그 합친 스토어를 _App으로 가져와서 최상위 태그인 PersistGate로 감싼다 

새로고침시 reducer 함수가 아닌 persist 함수가 요청함수로 실행하면서
REHYDRATE가 실행되서 기존의 상태값이 새로고침에도 불구하고 사라지지 않고 보존된다. 

```
# 메인 페이지
![image](https://user-images.githubusercontent.com/52556956/169857483-562253c2-202f-4178-af33-f0c4f7bbf355.png)

![image](https://user-images.githubusercontent.com/52556956/169864466-cb513106-66d7-45b1-8287-b4e81199af73.png)

![image](https://user-images.githubusercontent.com/52556956/169864443-5f3f63a0-3654-4cfe-a98c-23f04bf7dace.png)


# 로그인 페이지
![image](https://user-images.githubusercontent.com/52556956/169857539-3505a779-633b-4be6-8551-9ee9301881f7.png)

![image](https://user-images.githubusercontent.com/52556956/169857666-d3ce3f20-309d-4803-8258-cfa27461eb6d.png)

![image](https://user-images.githubusercontent.com/52556956/169862165-e385a912-d49c-447f-b78b-96dd0288ba27.png)

# 저잣거리 페이지

![image](https://user-images.githubusercontent.com/52556956/169857712-4741744e-e888-4eeb-ba72-74a679e09f57.png)

![image](https://user-images.githubusercontent.com/52556956/169857779-b1059f84-cc4c-4a4a-bdc1-805c12eeb22e.png)

![image](https://user-images.githubusercontent.com/52556956/169862000-ca82f9f6-17fc-4200-9b58-6f46fa9f3bfc.png)

# 챗봇 선물 추천 페이지

![image](https://user-images.githubusercontent.com/52556956/169857921-5c6af54f-d356-4f97-a79f-417d7cb8eee7.png)

![image](https://user-images.githubusercontent.com/52556956/169857980-2e3d51e6-2429-4570-9007-992fa65c5151.png)

![image](https://user-images.githubusercontent.com/52556956/169858252-b9bca3b5-a307-47a5-b9ff-607202ff0368.png)

![image](https://user-images.githubusercontent.com/52556956/169858329-6d074722-bdca-4bc4-bd1b-d5b7b53d5269.png)

![image](https://user-images.githubusercontent.com/52556956/169858400-5896a19f-9a8b-434b-91e6-2bf91c6ea4ee.png)

![image](https://user-images.githubusercontent.com/52556956/169858476-10ae6a5d-2795-4404-ad6c-ed11f5ed95af.png)


# 사랑방 페이지

![image](https://user-images.githubusercontent.com/52556956/169858972-5b68f70f-2d64-4ea9-88b7-a245c6368b2b.png)

![image](https://user-images.githubusercontent.com/52556956/169859071-ee2f1679-ee93-4291-a54a-d21fd69a8be2.png)

![image](https://user-images.githubusercontent.com/52556956/169859090-7a17383f-4a64-412b-b08b-c041e8ea69c9.png)

![image](https://user-images.githubusercontent.com/52556956/169859106-45c31100-aeaa-48c4-867c-f5f0b5a8ce50.png)

# 호패 페이지
![image](https://user-images.githubusercontent.com/52556956/169859350-847f5229-ac59-487c-b06d-33502dc06c01.png)

![image](https://user-images.githubusercontent.com/52556956/169860954-5b1689a5-3ae0-4d5e-8525-61c80efcf783.png)

![image](https://user-images.githubusercontent.com/52556956/169859577-2081c5b1-4c6a-49b6-876e-0b732178b0ad.png)

![image](https://user-images.githubusercontent.com/52556956/169859640-f37cde2f-e531-46db-a0e6-fd040d32b37d.png)

![image](https://user-images.githubusercontent.com/52556956/169859669-a599565d-9dbc-4f57-95ec-f7615716b72e.png)

![image](https://user-images.githubusercontent.com/52556956/169859823-79695dc1-11bb-4360-b33f-d3bf98f013fd.png)

![image](https://user-images.githubusercontent.com/52556956/169859708-af274713-2f44-4f30-8c57-a935976e8410.png)

![image](https://user-images.githubusercontent.com/52556956/169859865-b883da2a-67c1-4df2-8837-377011d19b37.png)

![image](https://user-images.githubusercontent.com/52556956/169859894-1df433a8-55f7-413a-b73a-8bcbb0be2c84.png)

![image](https://user-images.githubusercontent.com/52556956/169732831-9f010f62-8c26-4291-9dd8-3548846dc6be.png)

SEO가 아쉽다 시간이 날 때 상승시켜보자
ondo때와 다른 점

![image](https://user-images.githubusercontent.com/52556956/169733650-766b1ce5-fe39-4817-a6a7-ca5d27ed8467.png)

![image](https://user-images.githubusercontent.com/52556956/169733729-628a6668-32da-4651-bcbc-4297297a3519.png)

