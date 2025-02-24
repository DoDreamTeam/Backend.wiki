## 목차
- [ERD](https://github.com/DoDreamTeam/Backend/wiki/ER-%EB%8B%A4%EC%9D%B4%EC%96%B4%EA%B7%B8%EB%9E%A8/_edit#erd)
- [사용자(users) + 알림(notifications)](https://github.com/DoDreamTeam/Backend/wiki/ER-%EB%8B%A4%EC%9D%B4%EC%96%B4%EA%B7%B8%EB%9E%A8/_edit#%EC%82%AC%EC%9A%A9%EC%9E%90users--%EC%95%8C%EB%A6%BCnotifications)
- [문제집(book) + 문제집 북마크(bookmark)](https://github.com/DoDreamTeam/Backend/wiki/ER-%EB%8B%A4%EC%9D%B4%EC%96%B4%EA%B7%B8%EB%9E%A8/_edit#%EB%AC%B8%EC%A0%9C%EC%A7%91book--%EB%AC%B8%EC%A0%9C%EC%A7%91-%EB%B6%81%EB%A7%88%ED%81%ACbookmark)
- [문제집 댓글(book_comment) + 문제집 댓글 좋아요(book_comment_like)](https://github.com/DoDreamTeam/Backend/wiki/ER-%EB%8B%A4%EC%9D%B4%EC%96%B4%EA%B7%B8%EB%9E%A8/_edit#%EB%AC%B8%EC%A0%9C%EC%A7%91-%EB%8C%93%EA%B8%80book_comment--%EB%AC%B8%EC%A0%9C%EC%A7%91-%EB%8C%93%EA%B8%80-%EC%A2%8B%EC%95%84%EC%9A%94book_comment_like)
- [사용자의 문제집(user_book) + 문제(question)](https://github.com/DoDreamTeam/Backend/wiki/ER-%EB%8B%A4%EC%9D%B4%EC%96%B4%EA%B7%B8%EB%9E%A8/_edit#%EC%82%AC%EC%9A%A9%EC%9E%90%EC%9D%98-%EB%AC%B8%EC%A0%9C%EC%A7%91user_book--%EB%AC%B8%EC%A0%9Cquestion)
- [사용자가 푼 문제들(user_answer)](https://github.com/DoDreamTeam/Backend/wiki/ER-%EB%8B%A4%EC%9D%B4%EC%96%B4%EA%B7%B8%EB%9E%A8/_edit#%EC%82%AC%EC%9A%A9%EC%9E%90%EA%B0%80-%ED%91%BC-%EB%AC%B8%EC%A0%9C%EB%93%A4user_answer)
- [문제 댓글(question_comment) + 문제 댓글 좋아요(question_comment_like)](https://github.com/DoDreamTeam/Backend/wiki/ER-%EB%8B%A4%EC%9D%B4%EC%96%B4%EA%B7%B8%EB%9E%A8/_edit#%EB%AC%B8%EC%A0%9C-%EB%8C%93%EA%B8%80question_comment--%EB%AC%B8%EC%A0%9C-%EB%8C%93%EA%B8%80-%EC%A2%8B%EC%95%84%EC%9A%94question_comment_like)
- [스터디(study) + 스터디 멤버(studyMember)](https://github.com/DoDreamTeam/Backend/wiki/ER-%EB%8B%A4%EC%9D%B4%EC%96%B4%EA%B7%B8%EB%9E%A8/_edit#%EC%8A%A4%ED%84%B0%EB%94%94study--%EC%8A%A4%ED%84%B0%EB%94%94-%EB%A9%A4%EB%B2%84studymember)
- [공지사항(notice) + 공지사항 댓글(notice_comment)](https://github.com/DoDreamTeam/Backend/wiki/ER-%EB%8B%A4%EC%9D%B4%EC%96%B4%EA%B7%B8%EB%9E%A8/_edit#%EA%B3%B5%EC%A7%80%EC%82%AC%ED%95%ADnotice--%EA%B3%B5%EC%A7%80%EC%82%AC%ED%95%AD-%EB%8C%93%EA%B8%80notice_comment)
- [공지사항 댓글 좋아요(notice_comment_like) + 문제 추가(study_user_answer)](https://github.com/DoDreamTeam/Backend/wiki/ER-%EB%8B%A4%EC%9D%B4%EC%96%B4%EA%B7%B8%EB%9E%A8/_edit#%EA%B3%B5%EC%A7%80%EC%82%AC%ED%95%AD-%EB%8C%93%EA%B8%80-%EC%A2%8B%EC%95%84%EC%9A%94notice_comment_like--%EB%AC%B8%EC%A0%9C-%EC%B6%94%EA%B0%80study_user_answer)

<br/>

## ERD
|ERD|
|:---:|
|<img width="1000" alt="image" src="https://github.com/user-attachments/assets/6e3e0dab-f85b-4ebb-8322-4c10a94cae97" />|<img width="600" alt="image" src="https://github.com/user-attachments/assets/a7284e4e-4b62-4090-9e39-b1a3acd8d97c" />|

<br/>

## 사용자(users) + 알림(notifications) 
|users|notifications|
|:---:|:---:|
|<img width="500" alt="image" src="https://github.com/user-attachments/assets/669b8f24-0fe2-4047-9f35-d09e7b02bf52" />|<img width="500" alt="image" src="https://github.com/user-attachments/assets/7fce1f63-55de-410d-bf91-e378e0f3139a" />|

<br/>

## 문제집(book) + 문제집 북마크(bookmark)
|book|bookmark|
|:---:|:---:|
|<img width="500" alt="image" src="https://github.com/user-attachments/assets/97d2d9fc-a204-46cf-b186-dea73d9957e2" />|<img width="500" alt="image" src="https://github.com/user-attachments/assets/182e66c7-3a7f-4f0d-aee4-86b46e8ed91c" />|

<br/>

## 문제집 댓글(book_comment) + 문제집 댓글 좋아요(book_comment_like)
|book_comment|book_comment_like|
|:---:|:---:|
|<img width="500" alt="image" src="https://github.com/user-attachments/assets/fb9fef85-8ec2-4dd1-be0f-3674d5ff16da" />|<img width="500" alt="image" src="https://github.com/user-attachments/assets/95d5a864-e528-4332-8149-aa5e79dcabfb" />|

<br/>

## 사용자의 문제집(user_book) + 문제(question)
|user_book|question|
|:---:|:---:|
|<img width="500" alt="image" src="https://github.com/user-attachments/assets/63e0e7f7-8f39-4d21-971a-47d7e759a563" />|<img width="500" alt="image" src="https://github.com/user-attachments/assets/0aa9ed6c-0c28-4046-a7b1-2d6d512b211d" />|

<br/>

## 사용자가 푼 문제들(user_answer)
|user_answer|
|:---:|
|<img width="800" alt="image" src="https://github.com/user-attachments/assets/4ce055b7-12e9-45ef-9e45-463c6aa825bc" />|

<br/>

## 문제 댓글(question_comment) + 문제 댓글 좋아요(question_comment_like)
|question_comment|question_comment_like|
|:---:|:---:|
|<img width="500" alt="image" src="https://github.com/user-attachments/assets/cb6b9e9b-6873-406c-8288-e108b14f7cd5" />|<img width="500" alt="image" src="https://github.com/user-attachments/assets/f8f7739e-d00f-44cc-9a1f-ae3fcd31c33a" />|

<br/>

## 스터디(study) + 스터디 멤버(studyMember)
|study|studyMember|
|:---:|:---:|
|<img width="500" alt="image" src="https://github.com/user-attachments/assets/8d3c6810-c3e1-49c8-9961-b77f622d9965" />|<img width="500" alt="image" src="https://github.com/user-attachments/assets/72dabd29-2efb-4c10-89f6-8ebdf042b3e2" />|

<br/>

## 공지사항(notice) + 공지사항 댓글(notice_comment)
|notice|notice_comment|
|:---:|:---:|
|<img width="500" alt="image" src="https://github.com/user-attachments/assets/ad8f3033-3bf5-42cc-bd50-d824b10470da" />|<img width="500" alt="image" src="https://github.com/user-attachments/assets/f1405d65-e928-4fe5-9c8f-08fa8505eede" />|

<br/>

## 공지사항 댓글 좋아요(notice_comment_like) + 문제 추가(study_user_answer)
|notice_comment_like|study_user_answer|
|:---:|:---:|
|<img width="500" alt="image" src="https://github.com/user-attachments/assets/971adb45-085c-415d-8c6b-a7ea589b916f" />|<img width="500" alt="image" src="https://github.com/user-attachments/assets/c541fd14-f87d-40e7-ad4c-2e5a02319562" />|


