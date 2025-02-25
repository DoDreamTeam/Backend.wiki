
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

### 1️⃣ StudyService 코드의 장점과 개선할 점
<details>
<summary> StudyServiceImpl.java </summary>

``` java
package com.dodream.study.service;

import com.dodream.common.enumtype.Category;
import com.dodream.common.exception.BaseException;
import com.dodream.common.exception.ErrorCode;
import com.dodream.study.domain.StudyRequest;
import com.dodream.study.domain.StudyResponse;
import com.dodream.study.domain.StudyUpdateRequest;
import com.dodream.study.domain.StudyUpdateResponse;
import com.dodream.study.entity.Study;
import com.dodream.study.entity.StudyMember;
import com.dodream.study.enumtype.RoleEnum;
import com.dodream.study.repository.StudyMemberRepository;
import com.dodream.study.repository.StudyRepository;
import com.dodream.user.entity.User;
import com.dodream.util.CustomPageImpl;
import java.time.LocalDateTime;
import java.util.Arrays;
import java.util.List;
import java.util.Optional;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.cache.annotation.Cacheable;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.PageImpl;
import org.springframework.data.domain.Pageable;
import org.springframework.data.domain.Sort;
import org.springframework.http.ResponseEntity;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
@Slf4j
@RequiredArgsConstructor
public class StudyServiceImpl implements StudyService {

    private final StudyRepository studyRepository;
    private final StudyMemberRepository studyMemberRepository;

    private String getStatusStudyMember(Long studyId, Long userId) {
        Optional<RoleEnum> role = studyMemberRepository.findRoleByStudyIdAndUserId(studyId, userId);
        return role.map(RoleEnum::getRole).orElse(null);
    }

    // 메인 페이지 스터디 조회 (12개씩) - 비회원 + 회원 포함
    @Override
    @Transactional(readOnly = true)
    public Page<StudyResponse> getStudyList(User loginedUser, Pageable pageable, String category) {
        List<String> roles = Arrays.asList(RoleEnum.ROLE_MEMBER.getRole(), RoleEnum.ROLE_LEADER.getRole());
        Page<StudyResponse> studyList;

        if (category != null) {
            // 카테고리별 조회
            try {
                studyList = studyRepository.findByStudyCategory(pageable, Category.valueOf(category), roles);
            } catch (IllegalArgumentException e) {
                throw new BaseException(ErrorCode.STUDY_CATEGORY_ERROR);
            }
        } else {
            studyList = studyRepository.findAllStudy(pageable);
        }

        if (loginedUser != null) {
            studyList.getContent().forEach(study ->
                study.setStatus(getStatusStudyMember(study.getId(), loginedUser.getId()))
            );
        }

        return new CustomPageImpl<>(studyList.getContent(), pageable, studyList.getTotalElements());
    }

    // 검색어 (제목 + 내용 or 작성자) 조회
    @Override
    @Transactional(readOnly = true)
    @Cacheable(value = "studySearch",
        key = "#keyword + '_' + (#loginedUser != null ? #loginedUser.id : 'guest')",
        unless = "#result.isEmpty()")
    public Page<StudyResponse> searchStudiesByKeyword(Pageable pageable, User loginedUser, String keyword) {
        try {
            List<String> roles = Arrays.asList(RoleEnum.ROLE_MEMBER.getRole(), RoleEnum.ROLE_LEADER.getRole());
            Page<StudyResponse> studyList =
                studyRepository.findStudiesByTitleDescriptionOrUsername(pageable, keyword, roles);

            // 로그인한 사용자가 있을 경우 role 조회 및 설정
            if (loginedUser != null) {
                studyList.getContent().forEach(study ->
                    study.setStatus(getStatusStudyMember(study.getId(), loginedUser.getId()))
                );
            }

            return new CustomPageImpl<>(studyList.getContent(), pageable, studyList.getTotalElements());
        } catch (IllegalArgumentException e) {
            throw new BaseException(ErrorCode.STUDY_SEARCH_NOT_FOUND);
        }
    }

    @Override
    @Transactional
    public StudyResponse addStudy(User user, StudyRequest studyRequest) {
        Study study = studyRequest.toEntity(user);
        Study savedStudy = studyRepository.save(study);

        StudyMember studyMember = StudyMember.builder()
            .user(user)
            .study(savedStudy)
            .role(RoleEnum.ROLE_LEADER)
            .joinDate(LocalDateTime.now())
            .build();

        studyMemberRepository.save(studyMember);

        return StudyResponse.builder()
            .id(savedStudy.getId())
            .userId(savedStudy.getUser().getId())
            .title(savedStudy.getTitle())
            .username(user.getUsername())
            .description(savedStudy.getDescription())
            .userCount(0L)
            .createdAt(savedStudy.getCreatedAt())
            .updatedAt(savedStudy.getUpdatedAt())
            .category(Category.valueOf(savedStudy.getCategory().name()))
            .build();
    }

    @Override
    @Transactional
    public void deleteStudy(User user, Long id) {
        Study study = getStudy(id);
        checkUserRole(study.getId(), user);

        studyRepository.delete(study);
    }

    private Study getStudy(Long id) {
        return studyRepository.findById(id)
            .orElseThrow(() -> new BaseException(ErrorCode.STUDY_NOT_FOUND));
    }

    @Override
    @Transactional
    public StudyUpdateResponse updateStudy(User user, Long id,
        StudyUpdateRequest studyUpdateRequest) {
        Study study = getStudy(id);
        checkUserRole(study.getId(), user);
        study.updateStudy(studyUpdateRequest.getTitle(), studyUpdateRequest.getDescription());

        return StudyUpdateResponse.builder()
            .id(study.getId())
            .title(study.getTitle())
            .description(study.getDescription())
            .build();
    }

    // 내가 참여중인 스터디 조회 (스터디 제목, 유저명, 스터디 참가 인원수)
    // StudyMemberRepository를 통해 ROLE_MEMBER 또는 ROLE_LEADER에 해당하는 스터디 조회
    @Override
    @Transactional(readOnly = true)
    public Page<StudyResponse> getMyStudyList(Pageable pageable, User user) {
        Page<StudyResponse> myStudyList = studyMemberRepository.findByUserAndRoleIn(pageable, user,
            List.of(RoleEnum.ROLE_MEMBER, RoleEnum.ROLE_LEADER));

        List<StudyResponse> studyResponse = myStudyList.stream()
            .map(study -> StudyResponse.builder()
                .id(study.getId())
                .userId(study.getUserId())
                .title(study.getTitle())
                .category(study.getCategory())
                .description(study.getDescription())
                .username(study.getUsername())
                .userCount(study.getUserCount())
                .profileImage(study.getProfileImage())
                .updatedAt(study.getUpdatedAt())
                .createdAt(study.getCreatedAt())
                .build())
            .toList();

        return new CustomPageImpl<>(studyResponse, pageable, myStudyList.getTotalElements());
    }

    // 인기 스터디 조회
    @Override
    @Transactional(readOnly = true)
    @Cacheable(value = "popularStudyList")
    public Page<StudyResponse> getPopularStudyList(Pageable pageable, User loginedUser, Long userCount) {
        List<String> roles = Arrays.asList(RoleEnum.ROLE_MEMBER.getRole(), RoleEnum.ROLE_LEADER.getRole());
        Page<StudyResponse> studyList = studyRepository.findAllStudyWithMemberCount(pageable, roles);

        // 로그인한 사용자가 있을 경우 role 조회 및 설정
        if (loginedUser != null) {
            studyList.getContent().forEach(study ->
                study.setStatus(getStatusStudyMember(study.getId(), loginedUser.getId()))
            );
        }

        return new CustomPageImpl<>(studyList.getContent(), pageable, studyList.getTotalElements());
    }

    @Override
    @Transactional(readOnly = true)
    public StudyResponse findStudy(Long id, User user) {
        Study study = studyRepository.findById(id)
            .orElseThrow(() -> new BaseException(ErrorCode.STUDY_NOT_FOUND));

        StudyMember studyMember = studyMemberRepository.findByStudyAndUser(study, user)
            .orElseThrow(() -> new BaseException(ErrorCode.STUDY_MEMBER_NOT_FOUND));

        if (studyMember.getRole() != RoleEnum.ROLE_MEMBER && studyMember.getRole() != RoleEnum.ROLE_LEADER) {
            throw new BaseException(ErrorCode.ACCESS_DENIED);
        }

        return StudyResponse.builder()
            .id(study.getId())
            .title(study.getTitle())
            .userId(study.getUser().getId())
            .username(study.getUser() != null ? study.getUser().getUsername() : null)
            .profileImage(study.getUser() != null ? study.getUser().getProfileImage() : null)
            .description((study.getDescription()))
            .category(study.getCategory())
            .updatedAt(study.getUpdatedAt())
            .createdAt(study.getCreatedAt())
            .userCount(study.getStudyMembers().stream().count())
            .build();
    }

    @Override
    @Transactional(readOnly = true)
    public String existStudy(Long id, User user) {
        return studyMemberRepository.findRoleByStudyIdAndUser(id, user).orElse(null);
    }

    private void checkUserRole(Long study, User user) {
        Optional<RoleEnum> role =
            studyMemberRepository.findRoleByStudyIdAndUserId(study, user.getId());

        // 권한이 ROLE_LEADER 일 때 수정, 삭제 가능!
        if (role.isEmpty() || role.get() != RoleEnum.ROLE_LEADER) {
            throw new BaseException(ErrorCode.ACCESS_DENIED);
        }
    }
}
    
```
</details>

**✅ 장점**
- `@Transactional`, `@Cacheable` 등의 어노테이션을 사용하여 코드의 역할을 명확하게 구분
- `Optional`을 활용하여 null 처리를 안전하게 수행
- `StudyResponse`, `StudyUpdateResponse` 등의 DTO를 활용하여 응답 데이터를 일관되게 관리
- @Cacheable을 사용하여 자주 조회되는 데이터를 캐싱하여 성능 개선
- 커스텀 페이지 구현 `CustomPageImpl<>`을 활용하여 응답 데이터를 일관된 형태로 반환

**⚠️ 개선할 점**
- `checkUserRole()` 예외 메시지 개선
  - 현재 `ACCESS_DENIED` 예외만 발생시키는데, 더 구체적인 메시지를 제공하면 디버깅이 용이함
  - 예: `해당 스터디의 리더만 수정/삭제할 수 있습니다.`
<details>
<summary> example.java </summary>

``` java
private void checkUserRole(Long study, User user) {
    Optional<RoleEnum> role =
        studyMemberRepository.findRoleByStudyIdAndUserId(study, user.getId());

    if (role.isEmpty() || role.get() != RoleEnum.ROLE_LEADER) {
        throw new BaseException(ErrorCode.ACCESS_DENIED);
    }
}    
```
</details>

- @Cacheable 키 값 통일
  - `loginedUser`를 `logingedUser.getId()`로 저장 시 일관적인 키 관리가 가능
<details>
<summary> example.java </summary>

``` java
@Cacheable(value = "studySearch", key = "#keyword + '_' + (#loginedUser != null ? #loginedUser.id : 'guest')")    
```
</details>

<br/>

### 2️⃣ StudyRepository 코드의 장점과 개선할 점
<details>
<summary> StudyRepository.java </summary>

``` java
package com.dodream.study.repository;

import com.dodream.common.enumtype.Category;
import com.dodream.study.domain.StudyResponse;
import com.dodream.study.entity.Study;
import java.util.List;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import org.springframework.stereotype.Repository;

@Repository
public interface StudyRepository extends JpaRepository<Study, Long> {
    Study findByCategory(Category category);

    List<Study> findByTitleContainsOrDescriptionContainsOrderByTitleAsc(
        String titleKeyword, String descriptionKeyword);

    /* 스터디 카테고리별로 검색 */
    @Query("SELECT new com.dodream.study.domain.StudyResponse(s.id, s.user.id, s.title, s.user.username, s.user.profileImage, "
        + "s.description, s.category, null, s.updatedAt, s.createdAt, "
        + "(SELECT COUNT(sm) FROM StudyMember sm WHERE sm.study.id = s.id and sm.role IN :roles)) "
        + "FROM Study s "
        + "WHERE (:category IS NULL OR s.category = :category) ")
    Page<StudyResponse> findByStudyCategory(Pageable pageable, @Param("category") Category category, @Param("roles") List<String> roles);

    /* 스터디 키워드(제목 + 내용 or 사용자) 로 검색 */
    @Query("SELECT new com.dodream.study.domain.StudyResponse(s.id, s.user.id, s.title, s.user.username, s.user.profileImage, "
        + "s.description, s.category, null, s.updatedAt, s.createdAt,"
        + "(SELECT COUNT(sm) FROM StudyMember sm WHERE sm.study.id = s.id and sm.role IN :roles)) "
        + "FROM Study s "
        + "WHERE LOWER(s.title) LIKE LOWER(CONCAT('%', :keyword, '%')) "
        + "OR LOWER(s.description) LIKE LOWER(CONCAT('%', :keyword, '%')) "
        + "OR LOWER(s.user.username) LIKE LOWER(CONCAT('%', :keyword, '%'))")
    Page<StudyResponse> findStudiesByTitleDescriptionOrUsername(Pageable pageable, @Param("keyword") String keyword, @Param("roles") List<String> roles);

    /* 스터디 전체 조회 */
    @Query("SELECT new com.dodream.study.domain.StudyResponse(s.id, s.user.id, s.title, s.user.username, s.user.profileImage, "
        + "s.description, s.category, null, s.updatedAt, s.createdAt, "
        + "(SELECT COUNT(sm) FROM StudyMember sm WHERE sm.study.id = s.id)) FROM Study s")
    Page<StudyResponse> findAllStudy(Pageable pageable);

    /* 인기 스터디 조회 */
    @Query("SELECT new com.dodream.study.domain.StudyResponse(s.id, s.user.id, s.title, s.user.username, s.user.profileImage, "
        + "s.description, s.category, null, s.updatedAt, s.createdAt as update, "
        + "(SELECT COUNT(sm) FROM StudyMember sm WHERE sm.study.id = s.id and sm.role IN :roles) as count ) FROM Study s "
        + "ORDER BY count DESC, update DESC ")
    Page<StudyResponse> findAllStudyWithMemberCount(Pageable pageable, @Param("roles") List<String> roles);
}    
```
</details>

**✅ 장점**
- JPQL을 활용한 최적화된 쿼리 작성
  - `StudyResponse` DTO를 직접 조회하는 방식을 사용하여 엔티티 전체를 조회하지 않고 필요한 데이터만 가져오는 방식으로 최적화
  - 서브쿼리를 활용하여 `StudyMember`테이블에서 특정 역할을 가진 멤버 수를 바로 조회하여 추가적인 연산을 줄임
- 검색 기능의 확장성
  - `findStudiesByTitleDescriptionOrUsername()`메서드를 통해 `title`, `description`, `username`을 동시에 검색할 수 있어 유저의 검색 편의성 고려
  - LOWER() 함수 사용하여 대소문자 구분하지 않고 검색 가능하도록 처리
- 카테고리 및 인기 스터디 정렬
  - `findByStudyCategory()`, `findAllStudyWithMemberCount()`에서 정렬 기준을 설정하여 유의미한 데이터(스터디 가입자 수 기준 인기 스터디)를 조회할 수 있음
- 가독성 및 유지보수성 고려
  - `@Query` 어노테이션 활용하여 데이터 조회 로직을 명확하게 표현
  - `@Param`을 활용하여 파라미터를 명확히 지정하여 가독성 높임

**⚠️ 개선할 점**
- 서브쿼리 성능 문제
  - `StudyMember` 테이블을 조회하는 서브쿼리 가 여러 번 실행될 가능성이 높아, 성능 저하를 초래할 수 있음
    - `SELECT COUNT(sm) FROM StudyMember sm WHERE sm.study.id = s.id`
  - `JOIN FETCH` 또는 `LEFT JOIN`을 사용하여 StudyMember 테이블을 한 번의 조인으로 가져오는 방식 고려
<details>
<summary> solution.java </summary>

``` java
@Query("SELECT s, COUNT(sm) FROM Study s "
     + "LEFT JOIN StudyMember sm ON sm.study = s AND sm.role IN :roles "
     + "GROUP BY s")
Page<StudyResponse> findAllStudyWithMemberCountOptimized(Pageable pageable, @Param("roles") List<String> roles);
    
```
</details>  

- 동적 쿼리 적용 고려
  - 현재 `category` 검색과 키워드 검색 시 `@Query`를 사용하지만, 특정 조건이 없을 때에도 SQL이 실행됨
  - `QueryDSL`을 사용하여 동적 쿼리를 적용하면 조건에 따라 더 유연한 검색이 가능함 (추후 조건에 부합한 조회 기능 개발시 QueryDSL 활용 고려)

<br/>

### 3️⃣ StudyController 코드의 장점과 개선할 점
<details>
<summary> StudyController.java </summary>

``` java
package com.dodream.study.controller;

import com.dodream.study.domain.NoticeRequest;
import com.dodream.study.domain.StudyMemberResponse;
import com.dodream.study.domain.StudyRequest;
import com.dodream.study.domain.StudyResponse;
import com.dodream.study.domain.StudyUpdateRequest;
import com.dodream.study.domain.StudyUpdateResponse;
import com.dodream.study.entity.StudyMember;
import com.dodream.study.service.StudyService;
import com.dodream.user.entity.User;
import java.util.List;
import lombok.RequiredArgsConstructor;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.domain.Sort;
import org.springframework.data.domain.Sort.Direction;
import org.springframework.data.web.PageableDefault;
import org.springframework.http.ResponseEntity;
import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.web.bind.annotation.DeleteMapping;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PatchMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequiredArgsConstructor
@RequestMapping("/api/study")
public class StudyController {

    private final StudyService studyService;

    // 스터디 전체 조회 (최신순 조회 + 카테고리별 전체 조회)
    @GetMapping("")
    public ResponseEntity<Page<StudyResponse>> getStudyList(
        @PageableDefault(page = 0, size = 12, sort = "createdAt",
            direction = Sort.Direction.DESC) Pageable pageable,
        @AuthenticationPrincipal User user,
        @RequestParam(value = "category", required = false) String category) {
        Page<StudyResponse> response = studyService.getStudyList(user, pageable, category);
        return ResponseEntity.ok(response);
    }

    // 인기 스터디 조회
    @GetMapping("/popular")
    public ResponseEntity<Page<StudyResponse>> getPopularStudyList(
        @PageableDefault(page = 0, size = 4, sort = "createdAt",
            direction = Sort.Direction.DESC) Pageable pageable,
        @AuthenticationPrincipal User user,
        @RequestParam(value = "sortByUserCount", required = false) Long userCount) {
        Page<StudyResponse> response = studyService.getPopularStudyList(pageable, user, userCount);
        return ResponseEntity.ok(response);
    }

    // 스터디 검색 조회 - updatedAt으로 DoDream에 수정
    @GetMapping("/search")
    public ResponseEntity<Page<StudyResponse>> searchStudies(
        @PageableDefault(page = 0, size = 12, sort = "updatedAt",
            direction = Sort.Direction.DESC) Pageable pageable,
        @AuthenticationPrincipal User user,
        @RequestParam(value = "keyword", required = false) String keyword) {
        Page<StudyResponse> response = studyService.searchStudiesByKeyword(pageable, user, keyword);
        return ResponseEntity.ok(response);
    }

    // 내가 참여중인 스터디 조회 (나의 스터디 멤버 상태가 Member or Leader 인 경우)
    @GetMapping("/my")
    public ResponseEntity<Page<StudyResponse>> getMyStudy(
        @PageableDefault(page = 0, size = 5, sort = "joinDate",
            direction = Direction.DESC) Pageable pageable, @AuthenticationPrincipal User user) {
        Page<StudyResponse> response = studyService.getMyStudyList(pageable, user);
        return ResponseEntity.ok(response);
    }

    // 스터디 생성
    @PostMapping("")
    public ResponseEntity<StudyResponse> createStudy(@AuthenticationPrincipal User user,
        @RequestBody StudyRequest studyRequest) {
//        studyRequest.setUsername(user.getUsername());
        StudyResponse studyResponse = studyService.addStudy(user, studyRequest);
        return ResponseEntity.ok(studyResponse);
    }

    // 스터디 개별 조회
    @GetMapping("/{id}")
    public ResponseEntity<StudyResponse> getStudyById(@PathVariable("id") Long id,
        @AuthenticationPrincipal User user) {
        StudyResponse study = studyService.findStudy(id, user);
        return ResponseEntity.ok(study);
    }

    // 스터디 참여 여부
    @GetMapping("/participate/{id}")
    public ResponseEntity<String> getStudyParticipate(@PathVariable("id") Long id,
        @AuthenticationPrincipal User user) {
        return ResponseEntity.ok(studyService.existStudy(id, user));
    }


    // 스터디 삭제
    @DeleteMapping("/{id}")
    public ResponseEntity<StudyResponse> deleteStudy(@AuthenticationPrincipal User user,
        @PathVariable("id") Long id) {
        studyService.deleteStudy(user, id);
        return ResponseEntity.noContent().build();
    }

    // 스터디 수정
    @PatchMapping("/{id}")
    public ResponseEntity<StudyUpdateResponse> updateStudy(@AuthenticationPrincipal User user,
        @PathVariable("id") Long id, @RequestBody StudyUpdateRequest studyUpdateRequest) {
        StudyUpdateResponse updateResponse = studyService.updateStudy(user, id ,studyUpdateRequest);
        return ResponseEntity.ok(updateResponse);
    }

}
    
```
</details>

**✅ 장점**
- 도메인과 역할 구분
  - `/api/study` 경로에 대해 스터디 관련 CRUD 및 조회 기능 제공에 대한 컨트롤러로, 목적을 분명하게 정의함
  - RESTful API 원칙을 따르고 있으며, HTTP 메서드를 적절하게 활용
- Spring Security를 활용한 인증 처리
  - `@AuthenticationPrincipal User user`를 통해 현재 로그인한 사용자의 정보를 컨트롤러에서 직접 받아옴
  - 서비스 계층에서 사용자의 권한을 확인하여 적절한 요청을 수행하도록 설계
- 페이징(Pageable) 처리
  - `@PageableDefault`를 활용하여 기본 페이지 크기, 정렬 기준 지정
  - `Page<StudyResponse>`를 반환하도록 설계하여 대량의 데이터를 효율적으로 처리하도록 설계


**⚠️ 개선할 점**
- `@RequestParam(value = "category", required = false)`의 데이터 타입 명확화
  - 현재 `category`가 String 타입으로 처리되고 있는데, 실제 `Category` Enum을 사용하는 경우 변환이 필요
  - `@RequestParam Category category`형태로 변경하고, 예외 발생 시 적절한 에러 핸들링을 추가하는 것이 좋을 것으로 판단

<br/>

### 4️⃣ Study Entity의 설명 및 개선할 점
<details>
<summary> Study.java </summary>

``` java
package com.dodream.study.entity;

import com.dodream.common.enumtype.Category;
import com.dodream.user.entity.User;
import com.fasterxml.jackson.databind.annotation.JsonDeserialize;
import com.fasterxml.jackson.databind.annotation.JsonSerialize;
import com.fasterxml.jackson.datatype.jsr310.deser.LocalDateTimeDeserializer;
import com.fasterxml.jackson.datatype.jsr310.ser.LocalDateTimeSerializer;
import jakarta.persistence.CascadeType;
import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.EntityListeners;
import jakarta.persistence.EnumType;
import jakarta.persistence.Enumerated;
import jakarta.persistence.FetchType;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.JoinColumn;
import jakarta.persistence.ManyToOne;
import jakarta.persistence.OneToMany;
import jakarta.persistence.Table;
import java.time.LocalDateTime;
import java.util.List;
import lombok.AccessLevel;
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Getter;
import lombok.NoArgsConstructor;
import lombok.Setter;
import org.hibernate.annotations.DynamicUpdate;
import org.springframework.data.annotation.CreatedDate;
import org.springframework.data.annotation.LastModifiedDate;
import org.springframework.data.jpa.domain.support.AuditingEntityListener;

@Entity
@Table(name = "study")
@EntityListeners(AuditingEntityListener.class)
@AllArgsConstructor(access = AccessLevel.PROTECTED)
@NoArgsConstructor(access = AccessLevel.PROTECTED)
@Getter
@Setter
@Builder
public class Study {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(updatable = false)
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "user_id", nullable = false)
    private User user;

    @Column(nullable = false)
    private String title;

    @Column(nullable = false)
    @Enumerated(EnumType.STRING)
    @Builder.Default
    private Category category = Category.CATEGORY_ETC;

    @Column(nullable = false)
    private String description;

    @CreatedDate
    @JsonSerialize(using = LocalDateTimeSerializer.class)
    @JsonDeserialize(using = LocalDateTimeDeserializer.class)
    @Column(name = "created_at")
    private LocalDateTime createdAt;

    @LastModifiedDate
    @Column(name = "updated_at")
    private LocalDateTime updatedAt;

    @OneToMany(mappedBy = "study", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<Notice> notices;

    @OneToMany(mappedBy = "study", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<StudyMember> studyMembers;

    @OneToMany(mappedBy = "study", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<StudyUserAnswer> studyUserAnswers;

    public void updateStudy(String title, String description) {
        this.title = title;
        this.description = description;
    }
}    
```
</details>

**✅ 장점**
- `@EntityListeners(AuditingEntityListener.class)` -> 자동 생성일(createdAt)과 수정일(updatedAt) 관리
- `@AllArgsConstructor(access = AccessLevel.PROTECTED)`, `@NoArgsConstructor(access = AccessLevel.PROTECTED)`
  - 객체 생성을 제한하여 `Builder`패턴을 통해서만 객체 생성 유도
- `@ManyToOne(fetch = FetchType.LAZY)`
  - 지연 로딩(LAZY) 사용: 스터디 객체 조회 시 `user`를 즉시 가져오지 않고 필요할 때 가져옴 -> 성능 최적화
- `@JoinColumn(name = "user_id", nullable = false)`
  - 외래 키(FK)인 `user_id`를 생성
  - 스터디 생성자는 반드시 존재하므로 `nullable = false` 설정
- `@JsonSerialize`, `@JsonDeserialize`
  - Jackson을 사용하여 LocalDateTime을 JSON 직렬화/역직렬화 가능하도록 설정
- 연관관계 설정(@OneToMany, cascade, orphanRemoval)
  - `@OnetoMany(mappedBy = "study")`
     - `mappedBy = "study"` -> 연관관계의 주인은 `Notice`엔티티의 `study`필드
     - 즉, `Notice`엔티티가 `Study`를 참조하며 외래 키(`study_id`)를 가짐
  - `cascade = CascadeType.ALL`
     - 부모(`Study`)엔티티가 변경될 때 자식(`Notice`)엔티티도 함께 변경됨
     - `Study`가 삭제되면 관련된 `Notice`들도 자동 삭제됨
  - `orphanRemoval = true`
     - 부모(`Study`)에서 `Notice`를 삭제하면 DB에서도 삭제됨
     - `study.getNotices().remove(notice)` 하면 DB에서도 삭제됨

**⚠️ 개선할 점**
- 현재 `category`필드는 `@Column(nullable = false)`이 없어서 DB에 NULL이 들어갈 수 있음
  - `category`필드의 `@Column`설정 추가
<details>
<summary> Study.java </summary>
@Column(nullable = false)
@Enumerated(EnumType.STRING)
@Builder.Default
private Category category = Category.CATEGORY_ETC;
``` java
    
```
</details>

- `fetch = FetchType.LAZY`추가 (`@OneToMany`)
  - `@OneToMany`는 기본적으로 즉시 로딩(EAGER)이므로 불필요한 쿼리 실행을 방지하려면 `fetch = FetchType.LAZY`를 명시하는 것이 좋음
<details>
<summary> Study.java </summary>

``` java
@OneToMany(mappedBy = "study", fetch = FetchType.LAZY, cascade = CascadeType.ALL, orphanRemoval = true)    
```
</details>
- 프로젝트에서는 Study 엔티티에만 `@AllArgsConstructor(access = AccessLevel.PROTECTED`), `@NoArgsConstructor(access = AccessLevel.PROTECTED)`를 적용했는데 다른 엔티티에도 AccessLevel을 잘 활용하여 적용하면서 진행을 했어야 함. 이 부분에 대하여 앞으로 엔티티 개발 시 숙지할 것(아래 그림 참고)
<img width="500" alt="image" src="https://github.com/user-attachments/assets/9c70b025-87e3-4f8f-9135-11cf4d913e17" />

<br/>

### 5️⃣ N + 1 문제 해결 + COUNT 서브 쿼리 최적화 이슈
<details>
<summary> StudyMemberRepository.java </summary>

``` java
package com.dodream.study.repository;

import com.dodream.study.domain.StudyResponse;
import com.dodream.study.entity.Study;
import com.dodream.study.entity.StudyMember;
import com.dodream.study.enumtype.RoleEnum;
import com.dodream.user.entity.User;
import java.util.List;
import java.util.Optional;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import org.springframework.http.ResponseEntity;
import org.springframework.stereotype.Repository;

@Repository
public interface StudyMemberRepository extends JpaRepository<StudyMember, Long> {
    @Query("SELECT sm FROM StudyMember sm JOIN FETCH sm.user WHERE sm.study.id = :studyId AND sm.role = :role")
    Page<StudyMember> findByStudyMemberId(@Param("studyId") Long studyId, @Param("role") RoleEnum role, Pageable pageable);
    @Query("SELECT sm.role FROM StudyMember sm WHERE sm.study.id = :studyId AND sm.user.id = :userId")
    Optional<RoleEnum> findRoleByStudyIdAndUserId(@Param("studyId") Long studyId, @Param("userId") Long userId);

    @Query("SELECT new com.dodream.study.domain.StudyResponse(s.id, s.title, s.user.username, "
        + "s.user.profileImage, s.description, s.category, " +
        "(SELECT COUNT(sm2) FROM StudyMember sm2 WHERE sm2.study.id = s.id), s.updatedAt, s.createdAt) " +
        "FROM StudyMember sm " +
        "JOIN sm.study s " +
        "WHERE sm.user = :user " +
        "AND sm.role IN :roles")
    Page<StudyResponse> findByUserAndRoleIn(Pageable pageable, @Param("user") User user, @Param("roles") List<RoleEnum> roles);

    Optional<StudyMember> findByUserIdAndStudyId(Long userId, Long studyId);

    @Query("SELECT sm FROM StudyMember sm WHERE sm.study.id = :studyId AND sm.role = 'ROLE_LEADER'")
    Optional<StudyMember> findLeaderByStudyId(@Param("studyId") Long studyId);

    Optional<StudyMember> findByStudyAndUser(Study study, User user);

    @Query("SELECT sm.role FROM StudyMember sm WHERE sm.study.id = :id AND sm.user = :user")
    Optional<String> findRoleByStudyIdAndUser(@Param("id") Long id, @Param("user") User user);

}    
```
</details>

- `JOIN FETCH sm.user`를 사용하여 `StudyMember`조회 시 `User`엔티티를 한 번의 쿼리로 가져오므로 N+1 문제를 해결함
```java
@Query("SELECT sm FROM StudyMember sm JOIN FETCH sm.user WHERE sm.study.id = :studyId AND sm.role = :role")
Page<StudyMember> findByStudyMemberId(@Param("studyId") Long studyId, @Param("role") RoleEnum role, Pageable pageable);
```

- 현재 `(SELECT COUNT(sm2) FROM StudyMember sm2 WHERE sm2.study.id = s.id)`는 각 Study마다 추가 쿼리 발생시킴
  - 이를 해결하기 위해 LEFT JOIN + GROUP BY 활용하여 한 번의 쿼리로 가져올 수 있도록 작업
```java
@Query("SELECT new com.dodream.study.domain.StudyResponse(s.id, s.title, u.username, " +
       "u.profileImage, s.description, s.category, COUNT(sm), s.updatedAt, s.createdAt) " +
       "FROM StudyMember sm " +
       "JOIN sm.study s " +
       "JOIN s.user u " +
       "LEFT JOIN StudyMember sm2 ON sm2.study = s " +
       "WHERE sm.user = :user " +
       "AND sm.role IN :roles " +
       "GROUP BY s.id, u.username, u.profileImage, s.description, s.category, s.updatedAt, s.createdAt")
Page<StudyResponse> findByUserAndRoleIn(Pageable pageable, @Param("user") User user, @Param("roles") List<RoleEnum> roles);
```

<br/>


### 7. Test Code


**✅ 장점**
- `@Transactional`, `@Cacheable` 등의 어노테이션을 사용하여 코드의 역할을 명확하게 구분

**⚠️ 개선할 점**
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




