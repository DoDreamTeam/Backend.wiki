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



## 10/3 (목)



## 10/4 (금)



