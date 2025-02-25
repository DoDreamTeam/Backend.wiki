
## 1. DB

### ✅ 장점
- 정규화 및 무결성 유지
  - 모든 주요 엔티티(Users, Study, Book, Question, Notice 등)가 분리되어 있어 정규화가 잘 이루어짐
    - `users`, `study`, `book`, `question` 등이 별도의 테이블로 구성됨
    - 중복 데이터 발생 가능성을 고려한 동시에 데이터의 무결성을 유지할 수 있도록 구성됨
  - `FOREIGN KEY`를 활용하여 관계를 명확하게 정의
    - `study.user_id` -> `user_id` (스터디 생성자는 반드시 유효한 사용자여야 함)
- 역할(Role) 및 상태(State) 관리 명시
  - `study_member` 테이블에서 `role(LEADER, MEMBER, WAITING)`을 관리하여 스터디 그룹 내 역할을 명확하게 구분
  - `user_answer.evaluation (EVALUATION_BEFORE, EVALUATION_DONE, EVALUATION_SOSO, EVALUATION_UNKNOWN)` 을 활용하여 사용자의 문제 평가 상태를 저장
- 확장성을 고려한 좋아요(Lik) 및 댓글(Comment) 기능 분리
  - `notice_comment`, `question_comment`, `book_comment` 등으로 각각의 도메인에서 댓글을 관리
  - `*_comment_like` 테이블을 별도로 분리하여 좋아요(Like) 기능을 독립적으로 관리
    - 댓글이 많아져도 성능 저하 없이 확장 가능 (ex. `question_comment_like (quecomment_id, user_id)`
- 사용자 북마크 및 문제집 관리 기능
  - `bookmark` 테이블을 통해 사용자가 문제집을 북마크할 수 있도록 설계
  - `user_book`을 통해 사용자가 어떤 문제집을 보유하고 있는지 확인 가능(마이페이지에서 관리하도록 구현)

### ⚠️ 개선할 점 및 성능 최적화
- `ON DELETE CASCADE` 정책 적용 검토
  - 예를 들어 `users`를 삭제할 경우, 관련된 `bookmark`, `study_member`, `user_book`, `user_answer` 등의 데이터를 자동 삭제하는 정책이 필요
  - 이를 통해 데이터 정합성을 유지할 수 있음
  - 하지만 `ON DELETE CASCADE`를 과도하게 사용할 경우 부모 삭제 시 연쇄적으로 많은 데이터가 삭제될 위험이 있어 데이터 무결성을 유지하며 유연하게 처리할 수 있도록 `ON DELETE SET NULL`을 활용하는 것이 좋음

- `INDEX` 추가 검토
  - `book_id`, `question_id`, `study_id` 등 자주 조회되는 컬럼에 적절한 인덱스를 설정하면 성능을 향상 시킬 수 있음

<details>
<summary> index.sql </summary>

``` sql
CREATE INDEX idx_study_user ON study(user_id);
CREATE INDEX idx_book_user ON book(user_id);
CREATE INDEX idx_question_book ON question(book_id);    
```
</details>


- `ENUM` 대신 `CODE TABLE` 사용 고려
  - `ENUM`은 값이 고정되어 있기 때문에 새로운 카테고리를 추가하려면 DB 스키마의 변경이 필요함
  - 별도의 코드 테이블을 만들어 관리하면 확장성이 뛰어나고 유지보수가 용이함
  - 이후 `study` 테이블에서 `category`를 참조하도록 변경
<details>
<summary> category.sql </summary>

``` sql
CREATE TABLE category (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL UNIQUE
); 
```
</details>
<details>
<summary> edit.sql </summary>

``` sql
ALTER TABLE study ADD COLUMN category_id INT;
ALTER TABLE study ADD FOREIGN KEY (category_id) REFERENCES category(id);    
```
</details>

- `soft delete` 적용 고려
  - 현재 `is_deleted` 컬럼이 일부 테이블에만 존재함(`notice`, `notice_comment`, `bookmark`)
  - 일부 테이블에서만 `is_deleted` 컬럼을 사용할 경우 삭제 방식이 일관되지 않아 관리가 어려움
  - 모든 테이블에 `is_delted BOOLEAN DEFAULT FALSE`를 추가하고, DELETE 대신 UPDATE로 is_deleted 값을 변경하는 방식 사용
  - 데이터 삭제 시 `hard delete` 보다 `soft delete`를 사용하면 복구가 가능하고 데이터 무결성을 유지할 수 있음

<details>
<summary> example.sql </summary>

``` sql
UPDATE study SET is_deleted = TRUE WHERE id = 1;   
```
</details>

<br/>

## 2. Github 

### ✅ 장점
- Github Project 를 활용하여 Github의 Issue, Commit, Push, Pull Request 기능과 연동하여 프로젝트의 전반적인 관리 수행
- Github Action 을 활용한 Frontend, Backend 배포 자동화 구축
- Git 브랜치 전략을 사전에 수립하여 브랜치별 역할 분리 및 실시간 코드 관리
- 이슈 템플릿을 생성하여 이슈 발행 시 일관성 있는 내용을 작성할 수 있도록 구성
- 코드 리뷰를 통해 작성한 코드의 내용과 날짜를 팀원들과 공유

### ⚠️ 개선할 점
- 간혹 PR을 올릴 때 작업 단위별로 올리지 않고 작업한 내용을 한꺼번에 commit/push 하는 바람에 코드 리뷰에 많은 시간을 허비하는 경우가 발생
  - PR을 한꺼번에 올리게 되면 코드 리뷰할 때 확인해야 할 내용이 많아지기 때문에 질 좋은 코드 리뷰가 어려울 수 있음
  - 작은 단위로 나눠서 코드를 분석하고 수정하는 작업을 통해 문제와 오류를 더 빨리 찾아낼 수 있음
- 코드 리뷰가 마치 통과/미통과인 것처럼 인식되는 경우가 있었음
  - 코드 리뷰는 개발자가 개발을 잘할 수 있도록 서로의 문제점을 공유하며 효율적이고 유연한 코드를 작성하기 위한 과정임
  - 코드 리뷰가 단순히 개발 업무를 다 끝냈다는 식의 개념으로 인식이 되어서는 안 된다는 생각이 들었음
  - 코드 리뷰는 개발에 있어 생각의 폭을 넓히고 개발자 개인의 역량을 발전시키기 위한 목적으로 하는 것임을 인식해야 함

<br/>

## 3. Code(JPA, Redis, Java...)

### ✅ 장점



### ⚠️ 개선할 점
- 테스트 코드 작성 시 @DisplayName의 내용을 좀 더 상세하게 작성하지 못함
  - "공지사항 내용 업데이트" -> "스터디 파트의 공지사항 내용에 대한 업데이트 확인 과정입니다."
<details>
<summary> NoticeServiceTest.java </summary>

``` java
    // @DisplayName("공지사항 내용 업데이트")
    @DisplayName("스터디 파트의 공지사항 내용에 대한 업데이트 확인 과정입니다.")
    @Test
    public void testUpdateNotice() {
        // given (사전 준비)
        UpdateNoticeRequest request = new UpdateNoticeRequest();
        request.setContent("공지사항 업데이트");
        request.setDeleted(false);

        // when (테스트 진행할 행위)
        when(noticeRepository.findById(notice.getId())).thenReturn(Optional.of(notice));
        when(studyMemberRepository.findRoleByStudyIdAndUserId(study.getId(), user.getId())).thenReturn(Optional.of(RoleEnum.ROLE_LEADER));

        UpdateNoticeResponse response = noticeService.updateNotice(notice.getId(), request, user);

        // then (행위에 대한 결과 검증)
        assertThat(response.getContent()).isEqualTo("공지사항 업데이트");
        verify(noticeRepository, times(1)).findById(notice.getId());
    }
```
</details>






