# WEEK 1 스프린트 데일리 스크럼

- 스프린트 기간 : `2024-09-30 ~ 2024-10-04`

## 9/30 (월)

### Github 잔디심기 기능 적용

- EChart.react Custom
    - theme builder : https://echarts.apache.org/en/theme-builder.html
    - echart-for-react 라이브러리 : https://github.com/hustcc/echarts-for-react
    - 적용 예시 1: [https://velog.io/@chojs28/React에서-ECharts-사용하기](https://velog.io/@chojs28/React%EC%97%90%EC%84%9C-ECharts-%EC%82%AC%EC%9A%A9%ED%95%98%EA%B8%B0)
    - 적용 예시 2: https://velog.io/@iui9686/React-echarts
    - 적용 예시 3: https://dullyshin.github.io/2019/07/26/Echarts-heatmap/
- 깃허브 chart api : https://github.com/2016rshah/githubchart-api?tab=readme-ov-file
- **React Activity Calendar :**
    - https://www.npmjs.com/package/react-activity-calendar
    - https://grubersjoe.github.io/react-activity-calendar/?path=/docs/react-activity-calendar--docs

```json
[
  {
    "date": "2023-06-14",
    "count": 2,            // 문제 푼 횟수
    "level": 1
  },
  {
    "date": "2023-06-22",
    "count": 16,
    "level": 3
  }
]
```

### 비회원 / 회원

- 비회원
    - 문제만 볼 수 있음, 제출은 안 됨
    - Read만 됨
    - 문제 생성 클릭 시 로그인
- 회원
    - 스터디방 접근 페이지
        - 스터디 목록은 보이는데 들어가지지 않음
        - 신청도 안 됨

### 스터디방

- 스터디방 가입 시 이메일 인증 절차!? => 고려 중
- 참고링크
  - https://www.google.com/search?q=Springboot+%EC%95%8C%EB%A6%BC+sSE&rlz=1C5CHFA_enKR1067KR1068&oq=Springboot+%EC%95%8C%EB%A6%BC+sSE&gs_lcrp=EgZjaHJvbWUyBggAEEUYOTIKCAEQABgIGA0YHjIKCAIQABiABBiiBDIKCAMQABiABBiiBDIKCAQQABiABBiiBDIKCAUQABiABBiiBNIBCDY1NzRqMGo3qAIAsAIA&sourceid=chrome&ie=UTF-8
  - https://back-stead.tistory.com/105
  - https://afuew.tistory.com/22
  - https://velog.io/@no-oneho/Spring-Boot%EB%A1%9C-SSE%EB%A5%BC-%ED%86%B5%ED%95%9C-%EC%95%8C%EB%9E%8C-%EA%B5%AC%ED%98%84%ED%95%98%EA%B8%B0


### 알람 기능

- 내 문제집 댓글이 달렸을 때
- 내 페이지에 댓글 달렸을 때
- 스터디 가입 승인 (능동 / 수동)
    - 문제집
    - 스터디
    - 공개/비공개 - 승인 절차 필요
- 스프링부트 알림 기능
    - SSE 활용하여 알림 기능 구현하기

### MVP

- 로그인 (소셜 로그인 기능만 구현)
    - Google
    - KaKao
    - Naver
    - 로그인 후 기본 문제집 제공
- 문제집 만들기
    - 새로운 문제집 만들기 버튼 필요
    - 문제집 생성 입력란
        - 제목
        - 카테고리
        - 공개/비공개 여부
- 문제 만들기
    - 두 가지 케이스
        - 내가 직접 만들기
        - 북마크에서 내 문제 추가하기

### 미팅 일정
- 이번 주는 쉬는 날이 많아 오프라인 미팅을 이외에 온라인 미팅 일정 잡아서 프로젝트 진행
- 수요일 데일리 스크럼에서 협의


## 10/2 (수)
### MVP

- 로그인
    - Google
    - KaKao
    - Naver
    - 로그인 후 기본 문제집 제공
    - 참고
        - [[https://velog.io/@chaewon22/Spring-Security-JWT-Redis-회원가입로그인-기능-구현](https://velog.io/@chaewon22/Spring-Security-JWT-Redis-%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EA%B8%B0%EB%8A%A5-%EA%B5%AC%ED%98%84)](https://velog.io/@chaewon22/Spring-Security-JWT-Redis-%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EA%B8%B0%EB%8A%A5-%EA%B5%AC%ED%98%84)
    - 로그인 후 기본문제집 생성 (디폴트)
- 문제집
    - 문제집이 없으면 “**새 문제집 만들기**” 버튼 보여주기
    - 문제집 만들기
        - 새로운 문제집 만들기 버튼 필요
        - 문제집 생성 입력란
            - **제목**
            - **카테고리**
            - **공개/비공개 여부**
    - 문제집 페이지의 평가순 → 내가 푼 문제집 순으로 변경
        - 문제 풀이 완료 → count
        - 평가하기 - enum type
            - 학습하기
            - 이해완료
            - 애매해요
            - 모르겠어요
        - 컬럼 추가
            - 학습하기 → 애매하기, 완료
    - 문제집 수정
    - 문제집 삭제
- 문제
    - 문제 만들기
        - 내가 직접 만들기
    - 문제 저장하기
        - 북마크 클릭 시 내 문제집에 추가하기
            - 문제집이 없을 시
                - 새 문제집 만들기 추가하기
    - 문제 풀었을 때
        - 스터디에 추가하기 기능
            - 다중 선택으로 구현
                - 스터디 여러 개 선택 가능하도록
        - 평가하기
            - 이해 완료
            - 애매해요
            - 모르겠어요
    - 문제 수정
    - 문제 삭제
- 스터디
    - 스터디 메인페이지
        - 스터디 방 클릭 시 가입이 안 되어 있으면 가입 페이지으로 넘어감 ⇒ 모달 창으로 개발
        - 스터디 방 클릭 시 가입이 되어 있으면 스터디 방 페이지로 넘어감
    - 스터디 메인페이지 - 참여순
        - 스터디방에 가입한 회원 정보 참고
        - 카테고리 필터링
            - 최신순
            - 내 답안 제외
            - 내가 풀어야 할 문제
    - 누군가의 답변 페이지
        - 질문
        - 모범답안
        - 회원(닉네임)이 작성한 답안
        - 댓글
        - 좋아요
    - 스터디 만들기
        - 새로운 스터디 만들기 버튼 필요
    - 스터디 수정
    - 스터디 삭제
    - 스터디 생성 입력란
        - **스터디 제목**
        - **스터디 카테고리**
        - **스터디 설명**
        - 공지사항 (선택)
    - 스터디방 메인페이지에서 공지사항 수정, 삭제 가능
- Footer
    - 서비스 소개
    - DoDream Github 링크 (Word)

- 스터디방 관리자
    - 관리자만 보이는 톱니바퀴 버튼 기능 구현
    - 회원 관리
        - 회원 리스트 조회
        - 회원 상태
            - 승인 요청 (REQUEST)
            - 승인 완료 (COMPLETE)
            - 탈퇴 (WITHDRAW)
    - 방장 옮기기
        - 공지사항 안에 댓글 추가 (공지사항 댓글 테이블)
        - 회원 리스트 → 선택
        - 방장 선택된 이후에 알람
    
- 알림 (**SSE 활용)**
    - 내가 만든 문제집에 댓글이 달렸을 때
    - 내가 만든 스터디에 가입 신청을 했을 때
    - 내가 신청한 스터디에 가입 승인/거절 이 되었을 때
    - 나에게 방장 신청이 왔을 때
    - 스터디의 방장이 변경되었을 때
    
- 마이페이지
    - 공통페이지
        - 프로필 수정
        - 문제집
        - 공부한 내용 잔디 인증
    - 마이페이지
        - 내 문제집 - 페이지
            - 공개된 문제집
            - 북마크한 문제집
                - 문제 이동 기능?!
        - 내가 푼 문제들 - 페이지
        - 회원 탈퇴
            - 유저 테이블에서만 탈퇴 처리
                - WITHDRAW
                - 닉네임(inactive or 탈퇴한 사용자) 처리
        - 내가 참여중인 스터디 - 페이지
        - 공부내역
            - github 잔디와 비슷하게 구현
    - 좋아요, 댓글
        - 문제집 기준으로 보여주기
        - 좋아요 선택 스터디, 문제집 선택 가능
        - 댓글은 조회만 가능

***

### 기술 스택

- Front
    - React
    - React Router(react-router-dom)
    - tailwind CSS
    - Axios
    - Figma
- Back
    - Java 17
    - Framework
        - SpringBoot: 3.3.4
        - SpringSecurity
    - ORM
        - JPA(Java Persistence API**)**
    - DB
        - MySQL 8 버전
        - Redis : Cashing
    - 객체 스토리지 (프로필 이미지)
        - AWS S3(Simple Storage Storage)
- CI/CD
    - AWS EC2
    - Github Action
    - Docker

- 인텔리제이 Setting 관련
    - Github Wiki에 작성

- 테스트코드
    - Mockito
    - Junit

- API
    - Postman 문서로 구성

## 10/3 (목)



## 10/4 (금)



