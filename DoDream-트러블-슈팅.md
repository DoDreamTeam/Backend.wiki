
## 1. For queries With
|에러 내용|해결|
|:---:|:---:|
|<img width="600" alt="image" src="https://github.com/user-attachments/assets/9426beca-7f54-43a8-b09c-7716b9f7ca4b" />|<img width="600" alt="image" src="https://github.com/user-attachments/assets/888c1c66-f489-483b-a386-e8fd7b5e2d48" />|
- 컴파일 하는 과정에 다음과 같은 메세지가 뜨면서 에러가 발생하였습니다.
- 에러의 내용을 찾아보니 java 8버전 이상에서는 jpql 사용시에 파라미터에 스프링 데이터가 제공하는 @Param을 명시해야 된다는 내용이었습니다.
- 작성한 JPQL 구문의 파라미터 부분에 Spring에서 제공하는 @Param 어노테이션을 붙여서 해결하였습니다.

<br/>

## 2. 직렬화/역직렬화 이슈
### 이슈 메세지
![image](https://github.com/user-attachments/assets/eee9e067-a6be-4221-9cc5-f4e9d188cb46)

<br/>

|해결 내용 1|해결 내용 2|
|:---:|:---:|
|<img width="600" alt="image" src="https://github.com/user-attachments/assets/72e89b8e-3982-4068-b444-ce8248d4c2f5" />|<img width="600" alt="image" src="https://github.com/user-attachments/assets/a7eeadd1-145c-4c1e-b297-085e765af5a9" />|

- Spring Application을 실행하는 과정에서 "Java 8 data/time type..." 에러 메세지가 발생하였습니다.
- Java 8 부터 추가된 LocalDateTime 항목을 제대로 직렬화 or 역직렬화를 못하는 현상으로 확인되었습니다.
- JSON 데이터로 직렬화/역직렬화를 할 수 있는 의존성 라이브러리를 추가한 후 @JsonSerialize(직렬화), @JsonDeserialize(역직렬화), @JsonFormat(원하는 형태의 LocalDateTime 설정) 어노테이션 사용 후 프론트엔드와 백엔드가 날짜/시간 데이터를 정상적으로 주고 받을 수 있었습니다.




