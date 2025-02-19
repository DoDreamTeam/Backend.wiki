# DoDream 주요 기능에 대한 기술 소개

## 📌 Login

### ✔️ 소셜 로그인
- Google, Kakao, Naver 소셜 로그인을 할 수 있도록 구현하였습니다.
- 로그인 성공 시 accessToken, refreshToken이 생성되며 및 메인 페이지로 이동합니다.

### 💻 code
<details>
<summary> UserController.java </summary>

```java
import com.dodream.user.domain.AuthEnum;
import com.dodream.user.domain.LoginResponse;
import com.dodream.user.entity.User;
import com.dodream.user.service.UserService;
import com.dodream.util.TokenUtils;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import java.util.Map;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.apache.coyote.Response;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.server.ResponseStatusException;

@Slf4j
@RestController
@RequestMapping("/api")
@RequiredArgsConstructor
public class UserController {

    private final UserService userService;
    private final TokenUtils tokenUtils;

    @PostMapping("/oauth/{provider}")
    public ResponseEntity<?> oAuthUserCheck(@RequestParam("code") final String code,
        @PathVariable("provider") final String provider, HttpServletResponse res) {
        log.info("들어온 코드 값 > {}, {}", code, provider);
        AuthEnum auth = AuthEnum.fromString(provider);
        log.info(auth.toString());
        User user = userService.oAuthUser(code, auth);
        String accessToken = userService.login(user, res);
        LoginResponse loginResponse = LoginResponse
                .builder()
                .accessToken(accessToken)
                .build();
        return ResponseEntity.ok(loginResponse);
    }

    // token 재발급
    @PostMapping("/refresh-token")
    public ResponseEntity<LoginResponse> getRefreshToken(HttpServletResponse response, HttpServletRequest request) {
        // token 요청
        Map<String, String> newTokenMap = userService.refreshToken(request);

        // token 재발급 불가인 경우 401 error
        if (newTokenMap == null) {
            return ResponseEntity.status(HttpStatus.UNAUTHORIZED).body(null);
        }

        // refresh token 재발급
        tokenUtils.setRefreshTokenCookie(response, newTokenMap.get("refreshToken"));

        return ResponseEntity.ok(LoginResponse.builder().accessToken(newTokenMap.get("accessToken")).build());
    }
}
```
</details>

<details>
<summary> UserRepository.java </summary>

```java
package com.dodream.user.repository;

import com.dodream.user.entity.User;
import java.util.Optional;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

@Repository
public interface UserRepository extends JpaRepository<User, Long> {
    Optional<User> findByUsername(String username);
    Optional<User> findByProviderId(String providerId);

}
```
</details>

<details>
<summary> UserServiceImpl.java </summary>

```java
package com.dodream.user.service;

import com.dodream.security.JwtProvider;
import com.dodream.user.domain.AuthEnum;
import com.dodream.user.entity.User;
import com.dodream.user.repository.UserRepository;
import com.dodream.util.OAuth2Properties;
import com.dodream.util.TokenUtils;
import com.fasterxml.jackson.databind.JsonNode;
import jakarta.servlet.http.Cookie;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import jakarta.transaction.Transactional;
import java.net.URLDecoder;
import java.nio.charset.StandardCharsets;
import java.util.Map;
import java.util.Optional;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.cache.annotation.Cacheable;
import org.springframework.http.HttpEntity;
import org.springframework.http.HttpHeaders;
import org.springframework.http.HttpMethod;
import org.springframework.http.HttpStatus;
import org.springframework.http.MediaType;
import org.springframework.http.ResponseEntity;
import org.springframework.stereotype.Service;
import org.springframework.util.LinkedMultiValueMap;
import org.springframework.util.MultiValueMap;
import org.springframework.web.client.RestTemplate;
import org.springframework.web.server.ResponseStatusException;

@Slf4j
@Service
@RequiredArgsConstructor
public class UserServiceImpl implements UserService {

    private final UserRepository userRepository;
    private final OAuth2Properties oAuth2Properties;
    private final TokenUtils tokenUtils;
    private final JwtProvider jwtProvider;

    @Override
    public User oAuthUser(String code, AuthEnum provider) {
        // 1. code를 통해 provider에서 제공하는 accessToken 가져온다.
        String providedAccessToken = getAccessToken(code, provider);

        // 2. provider에서 제공하는 accessToken으로 oAuthUserInfo를 추출한다.
        JsonNode oAuthUserNode = generateOAuthUserNode(providedAccessToken, provider);
        return getOAuthUserInfo(oAuthUserNode, provider);
    }

    @Override
    @Transactional
    public String login(User user, HttpServletResponse res) {
        userRepository.save(user);
        Map<String, String> tokenMap = tokenUtils.generateToken(user);

        // DB에 기록(refresh)
        user.setRefreshToken(tokenMap.get("refreshToken"));

        // HEADER에 추가(refresh)
        tokenUtils.setRefreshTokenCookie(res, tokenMap.get("refreshToken"));

        // BODY에 추가(access)
        return tokenMap.get("accessToken");
    }

    // Refresh token을 쿠키에서 가져오는 메소드
    private String getRefreshTokenFromCookies(HttpServletRequest request) {
        Cookie[] cookies = request.getCookies();
        if(cookies != null) {
            for(Cookie cookie : cookies) {
                if (cookie.getName().equals("refreshToken")) {
                    return cookie.getValue();
                }
            }
        }
        return null;
    }

    // refresh token 재발급
    @Override
    public Map<String, String> refreshToken(HttpServletRequest request) {
        String refreshToken = getRefreshTokenFromCookies(request);
        log.info("리프레시 토큰: {}", refreshToken);

        // 만약 토큰이 유효하지 않으면 null 반환
        if (refreshToken == null || !jwtProvider.validateToken(refreshToken)) {
            return null;
        }

        // 유효한 토큰에서 id 추출
        String userId = jwtProvider.getUserIdByToken(refreshToken);
        log.info("추출한 username : {}", userId);

        // 사용자 조회 후 refreshToken 비교
        User user = userRepository.findById(Long.valueOf(userId)).orElse(null);
        if (user == null || !user.getRefreshToken().equals(refreshToken)) {
            return null;
        }

        // 새로운 토큰 생성 후 저장
        Map<String, String> tokenMap = tokenUtils.generateToken(user);
        user.setRefreshToken(tokenMap.get("refreshToken"));
        userRepository.save(user);

        return tokenMap;
    }


    public String getAccessToken(String code, AuthEnum provider) {
        // 설정 가져오기
        OAuth2Properties.Client client = oAuth2Properties.getClients().get(provider.getAuth());

        log.info(client.getClientId());
        log.info(client.getClientSecret());
        log.info(client.getRedirectUri());

        // 1. code를 통해 google에서 제공하는 accessToken 가져온다.
        String decodedCode = URLDecoder.decode(code, StandardCharsets.UTF_8);

        HttpHeaders headers = new HttpHeaders();
        headers.setContentType(MediaType.APPLICATION_FORM_URLENCODED);
        headers.setBasicAuth(client.getClientId(), client.getClientSecret());

        MultiValueMap<String, String> params = new LinkedMultiValueMap<String, String>();
        params.add("client_id", client.getClientId());
        params.add("client_secret", client.getClientSecret());
        params.add("code", decodedCode);
        params.add("grant_type", "authorization_code");
        params.add("redirect_uri", client.getRedirectUri());

        RestTemplate rt = new RestTemplate();
        HttpEntity<MultiValueMap<String, String>> requestEntity = new HttpEntity<>(params, headers);
        ResponseEntity<Map> responseEntity = rt.postForEntity(client.getTokenUri(), requestEntity,
            Map.class);

        if (!responseEntity.getStatusCode().is2xxSuccessful() || responseEntity.getBody() == null) {
            throw new ResponseStatusException(HttpStatus.NOT_FOUND, "사용자 정보를 가져올 수 없음");
        }

        return (String) responseEntity.getBody().get("access_token");
    }

    private JsonNode generateOAuthUserNode(String accessToken, AuthEnum provider) {
        // 설정 가져오기
        OAuth2Properties.Client client = oAuth2Properties.getClients().get(provider.getAuth());

        HttpHeaders headers = new HttpHeaders();
        headers.add("Authorization", "Bearer " + accessToken);

        RestTemplate rt = new RestTemplate();
        ResponseEntity<JsonNode> responseEntity = rt.exchange(client.getUserInfoRequestUri(),
            HttpMethod.GET, new HttpEntity<>(headers), JsonNode.class);

        if (!responseEntity.getStatusCode().is2xxSuccessful() || responseEntity.getBody() == null) {
            throw new ResponseStatusException(HttpStatus.NOT_FOUND, "사용자 정보를 가져올 수 없음");
        }

        return responseEntity.getBody();
    }

    private User getOAuthUserInfo(JsonNode oAuthUserNode, AuthEnum provider) {
        String providerId = null;
        String username = null;
        String profileImage = null;

        System.out.println(oAuthUserNode);

        if (provider.equals(AuthEnum.NAVER)) {
            providerId = oAuthUserNode.get("response").get("id").asText();
            username = oAuthUserNode.get("response").get("name").asText();
            profileImage = oAuthUserNode.get("response").get("profile_image").asText();
        } else if (provider.equals(AuthEnum.KAKAO)) {
            providerId = oAuthUserNode.get("id").asText();
            username = oAuthUserNode.get("properties").get("nickname").asText();
            profileImage = oAuthUserNode.get("properties").get("profile_image").asText();
        } else if (provider.equals(AuthEnum.GOOGLE)) {
            providerId = oAuthUserNode.get("sub").asText();
            username = oAuthUserNode.get("name").asText();
            profileImage = oAuthUserNode.get("picture").asText();
        }

        Optional<User> optionalUser = userRepository.findByProviderId(providerId);

        if (optionalUser.isEmpty()) {
            long num = 1L;
            String new_username = username;

            // Check if the username already exists and iterate until a unique one is found
            while (userRepository.findByUsername(new_username).isPresent()) {
                new_username = username + num;
                num++;
            }
            return User.builder()
                .providerId(providerId)
                .provider(provider.getAuth())
                .profileImage(profileImage)
                .username(new_username)
                .build();
        } else {
            return optionalUser.get();
        }
    }
}

```
</details>



<br/>

## 📌 Main

### ✔️ 메인 화면
- 인기 문제집, 인기 스터디를 북마크, 인원수 기준대로 조회 가능하도록 구현하였습니다.
- 문제집 제목 + 스터디 제목으로 검색할 수 있도록 구현하였습니다.


### 💻 code

<details>
<summary> MainController.java </summary>

``` java
package com.dodream.main.controller;

import com.dodream.main.domain.SearchResponse;
import com.dodream.main.service.SearchService;
import lombok.RequiredArgsConstructor;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.web.PageableDefault;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/api/search")
@RequiredArgsConstructor
public class MainController {
    private final SearchService searchService;

    // 문제집 제목 + 스터디 제목 으로 검색
    @GetMapping("")
    public ResponseEntity<Page<SearchResponse>> getSearchResult(
        @PageableDefault(page = 0, size = 12) Pageable pageable,
        @RequestParam(value = "keyword") String keyword) {
        Page<SearchResponse> searchResults = searchService.searchByKeyword(keyword, pageable);
        return ResponseEntity.ok(searchResults);
    }
}
```
</details>

<details>
<summary> MainRepository.java </summary>

``` java
package com.dodream.main.repository;

import com.dodream.book.entity.Book;
import com.dodream.study.entity.Study;
import com.dodream.study.enumtype.RoleEnum;
import java.util.List;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import org.springframework.stereotype.Repository;

@Repository
public interface MainRepository extends JpaRepository<Book, Long> {
    @Query("SELECT b FROM Book b WHERE b.title LIKE %:keyword% AND b.secret = false")
    Page<Book> findBooksByTitle(@Param("keyword") String keyword, Pageable pageable);

    @Query("SELECT s FROM Study s WHERE s.title LIKE %:keyword%")
    Page<Study> findStudiesByTitle(@Param("keyword") String keyword,
        Pageable pageable);

    @Query("SELECT COUNT(sm) " +
        "FROM StudyMember sm " +
        "WHERE sm.study.id = :studyId " +
        "AND sm.role IN :roles")
    Long countStudyMembersByRole(@Param("studyId") Long studyId,
        @Param("roles") List<RoleEnum> roles);
}
```
</details>

<details>
<summary> SearchServiceImpl.java </summary>

``` java
package com.dodream.main.service;

import com.dodream.book.domain.BookResponse;
import com.dodream.book.entity.Book;
import com.dodream.book.repository.BookmarkRepository;
import com.dodream.main.domain.SearchResponse;
import com.dodream.main.repository.MainRepository;
import com.dodream.study.domain.StudyResponse;
import com.dodream.study.entity.Study;
import com.dodream.study.enumtype.RoleEnum;
import com.dodream.user.entity.User;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;
import lombok.RequiredArgsConstructor;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.PageImpl;
import org.springframework.data.domain.Pageable;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
@RequiredArgsConstructor
public class SearchServiceImpl implements SearchService {
    private final MainRepository mainRepository;
    private final BookmarkRepository bookmarkRepository;

    @Override
    @Transactional(readOnly = true)
    public Page<SearchResponse> searchByKeyword(String keyword, Pageable pageable) {
        // 문제집 검색
        Page<Book> bookPage = mainRepository.findBooksByTitle(keyword, pageable);

        // 스터디 검색
        Page<Study> studyPage = mainRepository.findStudiesByTitle(keyword, pageable);

        // 결과를 결합
        List<SearchResponse> combinedResults = new ArrayList<>();

        // 문제집 결과 추가
        bookPage.getContent().forEach(book -> {
            // 문제집 작성자 정보
            User bookUser = book.getUser();

            boolean isBookmarked = (bookUser != null) && bookmarkRepository.existsByUserIdAndBookIdAndIsDeletedFalse(bookUser.getId(), book.getId());

            BookResponse bookResponse = BookResponse.builder()
                .id(book.getId())
                .title(book.getTitle())
                .userId(book.getUser() != null ? book.getUser().getId() : null)
                .username(book.getUser() != null ? book.getUser().getUsername() : null)
                .userProfile(book.getUser() != null ? book.getUser().getProfileImage() : null)
                .bookmarkCount(bookmarkRepository.countByBookAndIsDeletedFalse(book))
                .category(book.getCategory().name())
                .createdAt(book.getCreatedAt())
                .isBookmarked(isBookmarked) // 북마크 여부 추가
                .build();
            combinedResults.add(new SearchResponse(bookResponse));
        });

        // 스터디 결과 추가
        studyPage.getContent().forEach(study -> {
            // 멤버 권한 구분
            List<RoleEnum> rolesToCount = Arrays.asList(RoleEnum.ROLE_LEADER, RoleEnum.ROLE_MEMBER);
            Long userCount = mainRepository.countStudyMembersByRole(study.getId(), rolesToCount);

            // 스터디 작성자 정보
            StudyResponse studyResponse = StudyResponse.builder()
                .id(study.getId())
                .title(study.getTitle())
                .userId(study.getUser() != null ? study.getUser().getId() : null)
                .username(study.getUser() != null ? study.getUser().getUsername() : null)
                .profileImage(study.getUser() != null ? study.getUser().getProfileImage() : null)
                .userCount(userCount)
                .category(study.getCategory())
                .createdAt(study.getCreatedAt())
                .build();
            combinedResults.add(new SearchResponse(studyResponse));
        });

        // 반환할 Page 생성
        return new PageImpl<>(combinedResults, pageable, bookPage.getTotalElements() + studyPage.getTotalElements());
    }
}
```
</details>

<br/>

## 📌 Book

### ✔️ 문제집 관련 기능
- 문제집 CRUD + 문제 CRUD
- 문제집에 문제 추가 (내 문제집이 있는/없는 경우)
- 문제집 댓글 CRUD

### 💻 문제집 code

<details>
<summary> BookController.java </summary>

``` java
package com.dodream.book.controller;

import com.dodream.book.domain.BookRequest;
import com.dodream.book.domain.BookResponse;
import com.dodream.book.domain.BookUpdateRequest;
import com.dodream.book.domain.BookUpdateResponse;
import com.dodream.book.service.BookService;
import com.dodream.user.entity.User;
import java.util.List;
import java.util.Optional;
import lombok.RequiredArgsConstructor;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.domain.Sort;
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
@RequestMapping("/api/books")
@RequiredArgsConstructor
public class BookController {
    private final BookService bookService;

    // 문제집 전체/카테고리별 조회
    @GetMapping("")
    public ResponseEntity<Page<BookResponse>> getAllBooks(
        @PageableDefault(page = 0, size = 12, sort = "createdAt",
            direction = Sort.Direction.DESC) Pageable pageable,
        @RequestParam(value = "category", required = false) String category,
        @RequestParam(value = "sortBybookmarks", defaultValue = "false") boolean sortByBookmarks,
        @AuthenticationPrincipal User user) {
        Page<BookResponse> bookList = bookService.getBooks(category, pageable, sortByBookmarks, user);
        return ResponseEntity.ok(bookList);
    }

    // 인기 문제집 조회 (북마크 많은 순으로 4개)
    @GetMapping("/popular")
    public ResponseEntity<Page<BookResponse>> getPopularBooks(@AuthenticationPrincipal User user) {
        Page<BookResponse> popularBookList = bookService.getPopularBooks(user);
        return ResponseEntity.ok(popularBookList);
    }

    // 문제집 개별 조회
    @GetMapping("/{id}")
    public ResponseEntity<BookResponse> getBookById(@PathVariable("id") Long id,
        @AuthenticationPrincipal User user) {
        BookResponse book = bookService.getBook(id, user);
        return ResponseEntity.ok(book);
    }

    // 문제집 제목/카테고리 수정
    @PatchMapping("/{id}")
    public ResponseEntity<BookUpdateResponse> updateBook(@AuthenticationPrincipal User user, @PathVariable("id") Long id,
        @RequestBody BookUpdateRequest bookUpdateRequest) {

        BookUpdateResponse updateBookTitle = bookService.updateBook(user, id, bookUpdateRequest);
        return ResponseEntity.ok(updateBookTitle);
    }

    // 문제집 삭제
    @DeleteMapping("/{id}")
    public ResponseEntity<BookResponse> deleteBook(@AuthenticationPrincipal User user, @PathVariable("id") Long id) {
        bookService.deleteBook(id, user);
        return ResponseEntity.noContent().build(); // 204 No Content
    }

    // 문제집 생성
    @PostMapping("")
    public ResponseEntity<BookResponse> createBook(@AuthenticationPrincipal User user, @RequestBody BookRequest bookRequest) {
        bookRequest.setUsername(user.getUsername()); // user 가져오기
        BookResponse addedBook = bookService.addBook(user, bookRequest);
        return ResponseEntity.ok(addedBook);
    }

    // 문제집 제목으로 검색
    @GetMapping("/search")
    public ResponseEntity<Page<BookResponse>> searchBooks(
        @PageableDefault(page = 0, size = 12, sort = "createdAt",
            direction = Sort.Direction.DESC) Pageable pageable,
        @RequestParam(value = "keyword", required = false) String keyword,
        @AuthenticationPrincipal User user) {
        Page<BookResponse> bookList = bookService.searchBooksByKeyword(keyword, pageable, user);
        return ResponseEntity.ok(bookList);
    }

}
```
</details>

<details>
<summary> BookRepository.java </summary>

``` java
package com.dodream.book.repository;

import com.dodream.book.entity.Book;
import com.dodream.common.enumtype.Category;
import java.util.List;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import org.springframework.stereotype.Repository;

@Repository
public interface BookRepository extends JpaRepository<Book, Long> {

    // 공개 문제집 전체 북마크 순으로 조회
    @Query("SELECT b FROM Book b LEFT JOIN Bookmark bm ON b.id = bm.book.id AND bm.isDeleted = false GROUP BY b ORDER BY COUNT(bm.id) DESC")
    Page<Book> findAllBySecretFalseOrderByBookmarkCount(Pageable pageable);

    // 공개 문제집 전체 최신순 조회
    Page<Book> findAllBySecretFalseOrderByCreatedAtDesc(Pageable pageable);

    // 공개 문제집 카테고리별로 전체 북마크 순으로 조회
    @Query("SELECT b FROM Book b LEFT JOIN Bookmark bm ON b.id = bm.book.id AND bm.isDeleted = false WHERE b.category = :category GROUP BY b ORDER BY COUNT(bm.id) DESC")
    Page<Book> findAllByCategoryAndSecretFalseOrderByBookmarkCount(@Param("category") Category category, Pageable pageable);

    // 공개 문제집 카테고리별로 전체 최신순 조회
    Page<Book> findAllByCategoryAndSecretFalseOrderByCreatedAtDesc(Category category, Pageable pageable);

    // 문제집 제목으로 검색 (공개 문제집만 검색 가능) 최신순으로 정렬
    Page<Book> findAllByTitleContainingAndSecretFalseOrderByCreatedAtDesc(String title, Pageable pageable);

    Page<Book> findByUserIdAndSecretFalseOrderByCreatedAtDesc(Long userId, Pageable pageable);

    Page<Book> findByUserIdOrderByCreatedAtDesc(Long id, Pageable pageable);
}
```
</details>

<details>
<summary> BookServiceImpl.java </summary>

``` java
package com.dodream.book.service;

import com.dodream.book.domain.BookRequest;
import com.dodream.book.domain.BookResponse;
import com.dodream.book.domain.BookUpdateRequest;
import com.dodream.book.domain.BookUpdateResponse;
import com.dodream.book.entity.Book;
import com.dodream.book.repository.BookCommentRepository;
import com.dodream.book.repository.BookRepository;
import com.dodream.book.repository.BookmarkRepository;
import com.dodream.common.enumtype.Category;
import com.dodream.common.exception.BaseException;
import com.dodream.common.exception.ErrorCode;
import com.dodream.user.entity.User;
import java.util.List;
import java.util.Optional;
import javax.swing.text.html.Option;
import lombok.RequiredArgsConstructor;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.PageImpl;
import org.springframework.data.domain.PageRequest;
import org.springframework.data.domain.Pageable;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
@RequiredArgsConstructor
public class BookServiceImpl implements BookService {
    private final BookRepository bookRepository;
    private final BookmarkRepository bookmarkRepository;
    private final BookCommentRepository bookCommentRepository;

    @Override
    @Transactional(readOnly = true)
    public Page<BookResponse> getBooks(String category, Pageable pageable,
        boolean sortByBookmarks, User user) {
        if (category != null) {
            return getBookListByCategory(pageable, category, sortByBookmarks, user);
        } else {
            return getBookList(pageable, sortByBookmarks, user);
        }
    }

    // 문제집 전체 조회
    @Override
    @Transactional(readOnly = true)
    public Page<BookResponse> getBookList(Pageable pageable, boolean sortByBookmarks, User user) {
        Page<Book> bookPage;
        if (sortByBookmarks) {
            bookPage = bookRepository.findAllBySecretFalseOrderByBookmarkCount(pageable);
        } else {
            bookPage = bookRepository.findAllBySecretFalseOrderByCreatedAtDesc(pageable);
        }

        if (bookPage == null) {
            bookPage = Page.empty();
        }

        return convertToBookResponsePage(bookPage, user);
    }

    // 문제집 카테고리별 조회
    @Override
    @Transactional(readOnly = true)
    public Page<BookResponse> getBookListByCategory(Pageable pageable, String category,
            boolean sortByBookmarks, User user) {
        Category categoryEnum;
        try {
            categoryEnum = Category.valueOf(category.toUpperCase());
        } catch (IllegalArgumentException e) {
            throw new BaseException(ErrorCode.BOOK_CATEGORY_ERROR);
        }

        Page<Book> bookPage;
        if (sortByBookmarks) {
            bookPage = bookRepository.findAllByCategoryAndSecretFalseOrderByBookmarkCount(categoryEnum, pageable);
        } else {
            bookPage = bookRepository.findAllByCategoryAndSecretFalseOrderByCreatedAtDesc(categoryEnum, pageable);
        }

        if (bookPage == null) {
            bookPage = Page.empty();
        }

        return convertToBookResponsePage(bookPage, user);
    }

    // 문제집 북마크 많은 순 4개 조회
    @Override
    @Transactional(readOnly = true)
    public Page<BookResponse> getPopularBooks(User user) {
        Pageable pageable = PageRequest.of(0, 4);
        Page<Book> popularBooksPage = bookRepository.findAllBySecretFalseOrderByBookmarkCount(pageable);

        return convertToBookResponsePage(popularBooksPage, user);
    }

    // 문제집 개별 조회
    @Override
    @Transactional(readOnly = true)
    public BookResponse getBook(Long id, User user) {
        Book book = bookRepository.findById(id)
            .orElseThrow(() -> new BaseException(ErrorCode.BOOK_NOT_FOUND));

        boolean isBookmarked = (user != null) && bookmarkRepository.existsByUserIdAndBookIdAndIsDeletedFalse(user.getId(), book.getId());

        return BookResponse.builder()
            .id(book.getId())
            .title(book.getTitle())
            .userId(book.getUser() != null ? book.getUser().getId() : null)
            .username(book.getUser() != null ? book.getUser().getUsername() : null)
            .userProfile(book.getUser() != null ? book.getUser().getProfileImage() : null)
            .bookmarkCount(bookmarkRepository.countByBookAndIsDeletedFalse(book))
            .category(book.getCategory().name())
            .createdAt(book.getCreatedAt())
            .isBookmarked(isBookmarked) // 북마크 여부 추가
            .build();
    }

    // 문제집 제목으로 검색
    @Override
    @Transactional
    public Page<BookResponse> searchBooksByKeyword(String keyword, Pageable pageable, User user) {
        Page<Book> bookList = bookRepository.findAllByTitleContainingAndSecretFalseOrderByCreatedAtDesc(keyword, pageable);

        // 해당 검색어와 일치하는 문제집이 없는 경우 예외처리
        if(bookList.isEmpty()) {
            throw new BaseException(ErrorCode.BOOK_SEARCH_NOT_FOUND);
        }

        return convertToBookResponsePage(bookList, user);
    }

    // 문제집 생성
    @Override
    @Transactional
    public BookResponse addBook(User user, BookRequest bookRequest) {
        Book book = bookRequest.toEntity(user);
        Book savedBook = bookRepository.save(book);

        return BookResponse.builder()
            .id(savedBook.getId())
            .title(savedBook.getTitle())
            .userId(book.getUser() != null ? book.getUser().getId() : null)
            .username(user.getUsername())  // 현재 로그인한 사용자 이름
            .userProfile(book.getUser() != null ? book.getUser().getProfileImage() : null)
            .bookmarkCount(0L)             // 초기 북마크 수
            .category(savedBook.getCategory().name())
            .createdAt(savedBook.getCreatedAt()) // 실제 생성된 날짜 사용
            .build();
    }

    // 문제집 제목/카테고리 수정
    @Override
    @Transactional
    public BookUpdateResponse updateBook(User user, Long id, BookUpdateRequest request) {
        // Book 조회
        Book book = bookRepository.findById(id)
            .orElseThrow(() -> new BaseException(ErrorCode.BOOK_NOT_FOUND));

        // 문제집 소유자 확인
        if (!book.getUser().getId().equals(user.getId())) {
            throw new BaseException(ErrorCode.ACCESS_DENIED);
        }

        // title이 전달되었으면 수정
        if (request.getTitle() != null && !request.getTitle().trim().isEmpty()) {
            book.setTitle(request.getTitle());
        }

        // category가 전달되었으면 수정
        if (request.getCategory() != null && !request.getCategory().trim().isEmpty()) {
            // Category String을 Category Enum으로 변환
            Category category;
            try {
                category = Category.valueOf(request.getCategory()); // String -> Category Enum 변환
            } catch (IllegalArgumentException e) {
                throw new BaseException(ErrorCode.INVALID_EVALUATION); // 유효하지 않은 카테고리 처리
            }
            book.setCategory(category);
        }

        // 수정된 정보로 BookUpdateResponse 반환
        return BookUpdateResponse
            .builder()
            .id(book.getId())
            .title(book.getTitle())
            .category(book.getCategory().name())
            .build();
    }


    // 문제집 삭제
    @Override
    @Transactional
    public void deleteBook(Long id, User user) {
        Book book = bookRepository.findById(id)
            .orElseThrow(() -> new BaseException(ErrorCode.BOOK_NOT_FOUND));

        // 문제집 소유자 확인
        if (!book.getUser().getId().equals(user.getId())) {
            throw new BaseException(ErrorCode.ACCESS_DENIED);
        }

        bookmarkRepository.deleteByBook(book);
        bookCommentRepository.deleteByBookId(book.getId());
        bookRepository.delete(book);
    }

    // 전체 조회할때 사용하는 List
    private Page<BookResponse> convertToBookResponsePage(Page<Book> bookPage, User user) {
        List<BookResponse> bookResponses = bookPage.getContent().stream()
            .map(book -> {
                boolean isBookmarked = (user != null) && bookmarkRepository.existsByUserIdAndBookIdAndIsDeletedFalse(user.getId(), book.getId());

                return BookResponse.builder()
                    .id(book.getId())
                    .title(book.getTitle())
                    .userId(book.getUser() != null ? book.getUser().getId() : null)
                    .username(book.getUser() != null ? book.getUser().getUsername() : null)
                    .userProfile(book.getUser() != null ? book.getUser().getProfileImage() : null)
                    .bookmarkCount(bookmarkRepository.countByBookAndIsDeletedFalse(book))
                    .category(book.getCategory().name())
                    .createdAt(book.getCreatedAt())
                    .isBookmarked(isBookmarked) // 북마크 여부 추가
                    .build();
            })
            .toList();

        return new PageImpl<>(bookResponses, bookPage.getPageable(), bookPage.getTotalElements());
    }

}

```
</details>

---

### 💻 문제집 북마크 code
<details>
<summary> BookmarkController.java </summary>

``` java
package com.dodream.book.controller;

import com.dodream.book.domain.BookmarkResponse;
import com.dodream.book.service.BookmarkService;
import com.dodream.user.entity.User;
import lombok.RequiredArgsConstructor;
import org.springframework.http.ResponseEntity;
import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/api/books")
@RequiredArgsConstructor
public class BookmarkController {
    private final BookmarkService bookmarkService;

    @PostMapping("/{id}/bookmark")
    public ResponseEntity<BookmarkResponse> addBookToBookmark(@AuthenticationPrincipal User user, @PathVariable("id") Long id) {
        BookmarkResponse bookmarkResponse = bookmarkService.toggleBookmark(user, id);
        return ResponseEntity.ok(bookmarkResponse);
    }

}
```
</details>

<details>
<summary> BookmarkRepository.java </summary>

``` java
package com.dodream.book.repository;

import com.dodream.book.entity.Book;
import com.dodream.book.entity.Bookmark;
import com.dodream.user.entity.User;
import java.util.List;
import java.util.Optional;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

@Repository
public interface BookmarkRepository extends JpaRepository<Bookmark, Integer> {

    // 특정 문제집의 북마크 수 count (is_deleted = false 인 경우에만)
    long countByBookAndIsDeletedFalse(Book book);

    // 북마크하기
    Optional<Bookmark> findByUserAndBook(User user, Book book);

    // 유저 북마크 목록
    Page<Bookmark> findByUserIdAndIsDeletedFalseOrderByBookCreatedAtDesc(Long userId, Pageable pageable);

    // 문제집 ID로 삭제
    void deleteByBook(Book book);

    // 로그인한 사용자가 북마크 했는지 여부
    boolean existsByUserIdAndBookIdAndIsDeletedFalse(Long userId, Long bookId);
}

```
</details>

<details>
<summary> BookmarkServiceImpl.java </summary>

``` java
package com.dodream.book.service;

import com.dodream.book.domain.BookmarkResponse;
import com.dodream.book.entity.Book;
import com.dodream.book.entity.Bookmark;
import com.dodream.book.repository.BookRepository;
import com.dodream.book.repository.BookmarkRepository;
import com.dodream.common.exception.BaseException;
import com.dodream.common.exception.ErrorCode;
import com.dodream.user.entity.User;
import jakarta.transaction.Transactional;
import java.util.Optional;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;

@Service
@RequiredArgsConstructor
public class BookmarkServiceImpl implements BookmarkService {
    private final BookmarkRepository bookmarkRepository;
    private final BookRepository bookRepository;

    @Override
    @Transactional
    public BookmarkResponse toggleBookmark(User user, Long id) {
        // 북마크할 문제집
        Book book = bookRepository.findById(id)
            .orElseThrow(() -> new BaseException(ErrorCode.BOOK_NOT_FOUND));

        // 북마크 조회
        Optional<Bookmark> existingBookmark = bookmarkRepository.findByUserAndBook(user, book);
        BookmarkResponse bookmarkResponse;

        if (existingBookmark.isPresent()) {
            // 기존 북마크가 존재하는 경우 (북마크 취소)
            Bookmark bookmark = existingBookmark.get();
            boolean newIsDeleted = !bookmark.isDeleted(); // 새로운 isDeleted 값 계산

            // 업데이트된 북마크 저장
            bookmarkRepository.save(Bookmark.builder()
                .id(bookmark.getId())
                .isDeleted(newIsDeleted)
                .user(bookmark.getUser())
                .book(bookmark.getBook())
                .build());

            // 응답 객체 생성
            bookmarkResponse = BookmarkResponse.builder()
                .id(bookmark.getId())
                .isDeleted(newIsDeleted)
                .userId(user.getId())
                .bookId(book.getId())
                .build();

        } else {
            // 새로운 북마크 생성
            Bookmark newBookmark = Bookmark.builder()
                .user(user)
                .book(book)
                .isDeleted(false) // 기본값은 false
                .build();

            // 새로운 북마크 저장
            bookmarkRepository.save(newBookmark);

            // 응답 객체 생성
            bookmarkResponse = BookmarkResponse.builder()
                .id(newBookmark.getId())
                .isDeleted(false)
                .userId(user.getId())
                .bookId(book.getId())
                .build();
        }

        return bookmarkResponse;
    }

}
```
</details>

---

### 💻 문제집 댓글 code
<details>
<summary> BookCommentController.java </summary>

``` java
package com.dodream.book.controller;

import com.dodream.book.domain.BookCommentRequest;
import com.dodream.book.domain.BookCommentResponse;
import com.dodream.book.domain.BookCommentUpdateRequest;
import com.dodream.book.domain.BookCommentUpdateResponse;
import com.dodream.book.service.BookCommentService;
import com.dodream.user.entity.User;
import java.util.List;
import lombok.RequiredArgsConstructor;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.domain.Sort;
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
@RequestMapping("/api/books")
@RequiredArgsConstructor
public class BookCommentController {

    private final BookCommentService bookCommentService;

    // 댓글 조회 (최신순 / 좋아요 순으로 정렬 가능)
    @GetMapping("/{id}/comments")
    public ResponseEntity<Page<BookCommentResponse>> getAllComments(
        @PageableDefault(page = 0, size = 5, sort = "createdAt",
            direction = Sort.Direction.DESC) Pageable pageable,
        @PathVariable("id") Long id,
        @RequestParam(value = "sortByLikes", required = false) boolean isSortByLikes,
        @AuthenticationPrincipal User user) {
        Page<BookCommentResponse> bookCommentList = bookCommentService.getCommentList(pageable, id, isSortByLikes, user);
        return ResponseEntity.ok(bookCommentList);
    }

    // 댓글 생성
    @PostMapping("/{id}/comments")
    public ResponseEntity<BookCommentResponse> createComment(@PathVariable("id") Long id,
        @AuthenticationPrincipal User user, @RequestBody BookCommentRequest bookCommentRequest) {
        BookCommentResponse savedComment = bookCommentService.addComment(id, user, bookCommentRequest);
        return ResponseEntity.ok(savedComment);
    }

    // 댓글 수정
    @PatchMapping("/{id}/comments/{commentId}")
    public ResponseEntity<?> updateComment(@PathVariable("id") Long id, @PathVariable("commentId") Long commentId,
        @RequestBody BookCommentUpdateRequest bookCommentUpdateRequest, @AuthenticationPrincipal User user) {
        BookCommentUpdateResponse updatedComment = bookCommentService.updateComment(commentId, user, bookCommentUpdateRequest);
        return ResponseEntity.ok(updatedComment);
    }

    // 댓글 삭제
    @DeleteMapping("/{id}/comments/{commentId}")
    public ResponseEntity<Void> deleteComment(@PathVariable("id") Long id, @PathVariable("commentId") Long commentId
        , @AuthenticationPrincipal User user) {
        bookCommentService.deleteComment(commentId, user);
        return ResponseEntity.noContent().build(); // 204 No Content
    }

}
```
</details>

<details>
<summary> BookCommentRepository.java </summary>

``` java
package com.dodream.book.repository;

import com.dodream.book.entity.BookComment;
import com.dodream.book.entity.BookCommentLike;
import com.dodream.user.entity.User;
import java.util.List;
import java.util.Optional;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import org.springframework.stereotype.Repository;

@Repository
public interface BookCommentLikeRepository extends JpaRepository<BookCommentLike, Long> {

    // 좋아요 수 계산 (isDeleted가 false인 것들만)
    @Query("SELECT COUNT(bl) FROM BookCommentLike bl WHERE bl.commentId = :commentId AND bl.isDeleted = false")
    long countByCommentIdAndIsDeletedFalse(@Param("commentId") BookComment commentId);

    // 유저 좋아요 목록 조회
    Page<BookCommentLike> findByUserIdAndIsDeletedFalseOrderByCommentId_CreatedAtDesc(Long userId,
        Pageable pageable);

    // 좋아요 조회
    Optional<BookCommentLike> findByUserAndCommentId(User user, BookComment commentId);

    // comment ID로 삭제
    void deleteByCommentId(BookComment commentId);

    // 로그인한 사용자가 좋아요 했는지 여부
    boolean existsByUserIdAndCommentIdAndIsDeletedFalse(Long userId, BookComment commentId);

}
```
</details>


<details>
<summary> BookCommentServiceImpl.java </summary>

``` java
package com.dodream.book.service;

import com.dodream.book.domain.BookCommentRequest;
import com.dodream.book.domain.BookCommentResponse;
import com.dodream.book.domain.BookCommentUpdateRequest;
import com.dodream.book.domain.BookCommentUpdateResponse;
import com.dodream.book.entity.Book;
import com.dodream.book.entity.BookComment;
import com.dodream.book.repository.BookCommentLikeRepository;
import com.dodream.book.repository.BookCommentRepository;
import com.dodream.book.repository.BookRepository;
import com.dodream.common.exception.BaseException;
import com.dodream.common.exception.ErrorCode;
import com.dodream.notifications.enumtype.NotifyType;
import com.dodream.notifications.service.NotificationService;
import com.dodream.user.entity.User;
import java.time.LocalDateTime;
import java.util.List;
import java.util.stream.Collectors;
import lombok.RequiredArgsConstructor;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.PageImpl;
import org.springframework.data.domain.Pageable;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
@RequiredArgsConstructor
public class BookCommentServiceImpl implements BookCommentService {

    private final BookCommentRepository bookCommentRepository;
    private final BookCommentLikeRepository bookCommentLikeRepository;
    private final BookRepository bookRepository;
    private final NotificationService notificationService;


    @Override
    @Transactional(readOnly = true)
    public Page<BookCommentResponse> getCommentList(Pageable pageable, Long id, boolean isSortByLikes, User user) {
        // 문제집 ID가 존재하지 않는 경우 예외 처리
        if (!bookRepository.existsById(id)) {
            throw new BaseException(ErrorCode.BOOK_ID_NOT_FOUND);
        }

        Page<BookComment> comments;

        // 좋아요 순으로 정렬할 경우
        if (isSortByLikes) {
            comments = bookCommentRepository.findByBookIdOrderByLikeCountDesc(pageable, id);
        } else {
            comments = bookCommentRepository.findByBookIdOrderByCreatedAtDesc(pageable, id);
        }

        // 응답 객체 생성
        List<BookCommentResponse> responses = comments.stream()
            .map(comment -> {
                boolean isLiked = (user != null) && bookCommentLikeRepository.existsByUserIdAndCommentIdAndIsDeletedFalse(user.getId(), comment);

                return BookCommentResponse.builder()
                    .id(comment.getId())
                    .comment(comment.getComment())
                    .userId(comment.getUser().getId())
                    .username(
                        comment.getUser().getUsername() != null ? comment.getUser().getUsername()
                            : null)
                    .userProfile(comment.getUser().getProfileImage() != null ? comment.getUser().getProfileImage() : null)
                    .likeCount(bookCommentLikeRepository.countByCommentIdAndIsDeletedFalse(
                        comment)) // 좋아요 수 카운트
                    .bookId(comment.getBook().getId())
                    .createdAt(comment.getCreatedAt())
                    .isLiked(isLiked)
                    .build();
            })
            .collect(Collectors.toList());

        return new PageImpl<>(responses, pageable, comments.getTotalElements());
    }

    // 문제집 댓글 생성
    @Override
    @Transactional
    public BookCommentResponse addComment(Long id, User user,
        BookCommentRequest bookCommentRequest) {
        // 책 정보 조회
        Book book = bookRepository.findById(id)
            .orElseThrow(() -> new BaseException(ErrorCode.BOOK_NOT_FOUND));

        BookComment comment = BookComment.builder()
            .comment(bookCommentRequest.getComment())
            .user(user)
            .book(book)
            .createdAt(LocalDateTime.now())
            .build();

        // 댓글 저장
        BookComment savedComment = bookCommentRepository.save(comment);

        // 내 문제집 댓글 알림 신청 - 문제집 만든 사람에게 전송
        User bookCreator = book.getUser();
        String content =
            savedComment.getUser().getUsername() + "님이 "
                + book.getTitle() + "에 "
                + "댓글을 남겼습니다.";
        String url = "/api/books/" + savedComment.getBook().getId() + "/comments";

        notificationService.notifyDoDreamClient(
            bookCreator,
            NotifyType.BOOK_COMMENT,
            content,
            url,
            bookCreator.getUsername()
        );

        // 댓글 좋아요 여부
        boolean isLiked = (user != null) && bookCommentLikeRepository.existsByUserIdAndCommentIdAndIsDeletedFalse(user.getId(), comment);

        // 응답 객체 생성
        return BookCommentResponse.builder()
            .id(savedComment.getId())
            .comment(savedComment.getComment())
            .userId(savedComment.getUser().getId())
            .username(savedComment.getUser().getUsername() != null ? savedComment.getUser().getUsername() : null)
            .userProfile(comment.getUser().getProfileImage() != null ? comment.getUser().getProfileImage() : null)
            .bookId(savedComment.getBook().getId())
            .likeCount(0L) // 초기 좋아요 수 0
            .createdAt(savedComment.getCreatedAt())
            .isLiked(isLiked)
            .build();
    }

    // 문제집 댓글 수정
    @Override
    @Transactional
    public BookCommentUpdateResponse updateComment(Long commentId, User user, BookCommentUpdateRequest bookCommentUpdateRequest) {
        // 댓글 정보 조회
        BookComment comment = bookCommentRepository.findById(commentId)
            .orElseThrow(() -> new BaseException(ErrorCode.BOOK_COMMENT_NOT_FOUND));

        // 댓글 작성자 확인
        if (!comment.getUser().getId().equals(user.getId())) {
            throw new BaseException(ErrorCode.ACCESS_DENIED);
        }

        // 댓글 수정
        comment.updateComment(bookCommentUpdateRequest.getComment()); // 댓글 내용과 updatedAt 갱신

        // 응답 객체 생성
        return BookCommentUpdateResponse.builder()
            .userId(user.getId())
            .comment(comment.getComment()) // 수정된 댓글 내용 반환
            .build();
    }

    // 문제집 댓글 삭제
    @Override
    @Transactional
    public void deleteComment(Long commentId, User user) {
        // 댓글 정보 조회
        BookComment comment = bookCommentRepository.findById(commentId)
            .orElseThrow(() -> new BaseException(ErrorCode.BOOK_COMMENT_NOT_FOUND));

        // 댓글 작성자 확인
        if (!comment.getUser().getId().equals(user.getId())) {
            throw new BaseException(ErrorCode.ACCESS_DENIED);
        }

        // 댓글 삭제
        bookCommentLikeRepository.deleteByCommentId(comment);
        bookCommentRepository.delete(comment);
    }
}
```
</details>

---

### 💻 문제집 댓글 좋아요 code

<details>
<summary> BookCommentLikeController.java </summary>

``` java
package com.dodream.book.controller;

import com.dodream.book.domain.BookCommentLikeResponse;
import com.dodream.book.service.BookCommentLikeService;
import com.dodream.user.entity.User;
import lombok.RequiredArgsConstructor;
import org.springframework.http.ResponseEntity;
import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/api/books")
@RequiredArgsConstructor
public class BookCommentLikeController {
    private final BookCommentLikeService bookCommentLikeService;

    @PostMapping("/{id}/comments/{commentId}/like")
    public ResponseEntity<BookCommentLikeResponse> toggleCommentLike(@AuthenticationPrincipal User user, @PathVariable("id") Long id,
        @PathVariable("commentId") Long commentId) {
        BookCommentLikeResponse commentLike = bookCommentLikeService.toggleCommentLike(user, commentId);
        return ResponseEntity.ok(commentLike);
    }

}
```
</details>

<details>
<summary> BookCommentLikeRepository.java </summary>

``` java
package com.dodream.book.repository;

import com.dodream.book.entity.BookComment;
import com.dodream.book.entity.BookCommentLike;
import com.dodream.user.entity.User;
import java.util.List;
import java.util.Optional;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import org.springframework.stereotype.Repository;

@Repository
public interface BookCommentLikeRepository extends JpaRepository<BookCommentLike, Long> {

    // 좋아요 수 계산 (isDeleted가 false인 것들만)
    @Query("SELECT COUNT(bl) FROM BookCommentLike bl WHERE bl.commentId = :commentId AND bl.isDeleted = false")
    long countByCommentIdAndIsDeletedFalse(@Param("commentId") BookComment commentId);

    // 유저 좋아요 목록 조회
    Page<BookCommentLike> findByUserIdAndIsDeletedFalseOrderByCommentId_CreatedAtDesc(Long userId,
        Pageable pageable);

    // 좋아요 조회
    Optional<BookCommentLike> findByUserAndCommentId(User user, BookComment commentId);

    // comment ID로 삭제
    void deleteByCommentId(BookComment commentId);

    // 로그인한 사용자가 좋아요 했는지 여부
    boolean existsByUserIdAndCommentIdAndIsDeletedFalse(Long userId, BookComment commentId);

}

```
</details>

<details>
<summary> BookCommentLikeServiceImpl.java </summary>

``` java
package com.dodream.book.service;

import com.dodream.book.domain.BookCommentLikeResponse;
import com.dodream.book.entity.BookComment;
import com.dodream.book.entity.BookCommentLike;
import com.dodream.book.repository.BookCommentLikeRepository;
import com.dodream.book.repository.BookCommentRepository;
import com.dodream.common.exception.BaseException;
import com.dodream.common.exception.ErrorCode;
import com.dodream.user.entity.User;
import java.util.Optional;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
@RequiredArgsConstructor
public class BookCommentLikeServiceImpl implements BookCommentLikeService {
    private final BookCommentLikeRepository bookCommentLikeRepository;
    private final BookCommentRepository bookCommentRepository;

    @Override
    @Transactional
    public BookCommentLikeResponse toggleCommentLike(User user, Long commentId) {
        // 좋아요할 댓글 확인
        BookComment comment = bookCommentRepository.findById(commentId)
            .orElseThrow(() -> new BaseException(ErrorCode.BOOK_COMMENT_NOT_FOUND));

        // 좋아요 조회
        Optional<BookCommentLike> existingLike = bookCommentLikeRepository.findByUserAndCommentId(user, comment);
        BookCommentLikeResponse likeResponse;

        // 이미 좋아요가 존재하는 경우 (좋아요 취소)
        if (existingLike.isPresent()) {
            BookCommentLike like = existingLike.get();
            boolean newIsDeleted = !like.isDeleted(); // 새로운 isDeleted 값 계산

            // 업데이트된 좋아요 저장
            bookCommentLikeRepository.save(BookCommentLike.builder()
                .id(like.getId())
                .isDeleted(newIsDeleted)
                .user(like.getUser())
                .commentId(like.getCommentId())
                .build());

            // 응답 객체 생성
            likeResponse = BookCommentLikeResponse.builder()
                .id(like.getId())
                .isDeleted(newIsDeleted)
                .userId(user.getId())
                .commentId(comment.getId())
                .build();
        } else {
            // 새로운 좋아요 생성
            BookCommentLike newLike = BookCommentLike.builder()
                .user(user)
                .commentId(comment)
                .isDeleted(false) // 기본값은 false
                .build();

            // 새로운 좋아요 저장
            bookCommentLikeRepository.save(newLike);

            // 응답 객체 생성
            likeResponse = BookCommentLikeResponse.builder()
                .id(newLike.getId())
                .isDeleted(false)
                .userId(user.getId())
                .commentId(comment.getId())
                .build();
        }

        return likeResponse;

    }
}
```
</details>

---

### 💻 문제집 문제 code
<details>
<summary> QuestionController.java </summary>

``` java
package com.dodream.book.controller;

import com.dodream.book.domain.AddToMyBooksRequest;
import com.dodream.book.domain.AddToMyBooksResponse;
import com.dodream.book.domain.QuestionRequest;
import com.dodream.book.domain.QuestionResponse;
import com.dodream.book.domain.QuestionListResponse;
import com.dodream.book.service.QuestionService;
import com.dodream.user.entity.User;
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
@RequestMapping("/api/books")
@RequiredArgsConstructor
public class QuestionController {
    private final QuestionService questionService;

    // 문제 전체 조회 (최신순 조회)
    @GetMapping("/{id}/questions")
    public ResponseEntity<Page<QuestionListResponse>> getAllQuestions(
        @PageableDefault(page = 0, size = 5, sort = "createdAt", direction = Sort.Direction.DESC) Pageable pageable,
        @PathVariable("id") Long bookId,
        @AuthenticationPrincipal User user
    ) {
        // 최신순으로만 조회
        Page<QuestionListResponse> questionList = questionService.getQuestions(pageable, bookId, user);
        return ResponseEntity.ok(questionList);
    }


    // 내가 푼 문제 제외 조회하기
    @GetMapping("/{id}/questions/my")
    public ResponseEntity<Page<QuestionListResponse>> getMyQuestions(
        @PageableDefault(page = 0, size = 5, sort = "createdAt", direction = Direction.DESC) Pageable pageable,
        @PathVariable("id") Long bookId,
        @AuthenticationPrincipal User user
    ) {
        Page<QuestionListResponse> questionList = questionService.getQuestionsExceptMy(pageable, bookId, user);
        return ResponseEntity.ok(questionList);
    }

    // 문제 개별 조회 (문제 풀기 페이지)
    @GetMapping("/{id}/questions/{questionId}")
    public ResponseEntity<QuestionResponse> getQuestion(@PathVariable("id") Long id, @PathVariable("questionId") Long questionId) {
        QuestionResponse question = questionService.getOneQuestion(id, questionId);
        return ResponseEntity.ok(question);
    }

    // 문제 생성
    @PostMapping("/{id}/questions")
    public ResponseEntity<QuestionResponse> addQuestion(@PathVariable("id") Long id,
        @AuthenticationPrincipal User user, @RequestBody QuestionRequest questionRequest) {
        QuestionResponse addedQuestion = questionService.addQuestion(id, user, questionRequest);
        return ResponseEntity.ok(addedQuestion);
    }

    // 문제 수정 (문제, 모범답안 둘 다 수정 가능)
    @PatchMapping("/{id}/questions/{questionId}")
    public ResponseEntity<QuestionResponse> updateQuestion(@PathVariable("id") Long id,
        @PathVariable("questionId") Long questionId, @AuthenticationPrincipal User user,
        @RequestBody QuestionRequest questionRequest) {
        QuestionResponse response = questionService.updateQuestion(id, questionId, questionRequest, user);
        return ResponseEntity.ok(response);
    }

    // 문제 삭제
    @DeleteMapping("/{id}/questions/{questionId}")
    public ResponseEntity<QuestionResponse> deleteQuestion(@PathVariable("id") Long id,
        @PathVariable("questionId") Long questionId, @AuthenticationPrincipal User user) {
        questionService.deleteQuestion(id, questionId, user);
        return ResponseEntity.noContent().build(); // 204 No Content
    }

    // 문제를 내 문제집에 추가
    @PostMapping("/{id}/questions/{questionId}/books")
    public ResponseEntity<AddToMyBooksResponse> addQuestionToBooks(
        @AuthenticationPrincipal User user,
        @PathVariable("id") Long id,
        @PathVariable("questionId") Long questionId,
        @RequestBody AddToMyBooksRequest request) {

        AddToMyBooksResponse response = questionService.addQuestionToBooks(id, questionId, request, user);
        return ResponseEntity.ok(response);
    }

    // 문제 제목으로 검색해서 결과 조회
    @GetMapping("/{id}/questions/search")
    public ResponseEntity<Page<QuestionListResponse>> searchQuestions(
        @PathVariable("id") Long id,
        @RequestParam("keyword") String keyword, Pageable pageable) {
        Page<QuestionListResponse> questions = questionService.searchQuestions(id, keyword, pageable);
        return ResponseEntity.ok(questions);
    }

}

```
</details>

<details>
<summary> QuestionRepository.java </summary>

``` java
package com.dodream.book.repository;

import com.dodream.book.entity.Question;
import java.util.List;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

@Repository
public interface QuestionRepository extends JpaRepository<Question, Long> {

    // 최신순으로 문제 전체 조회 (문제, 생성 날짜만 보여짐)
    Page<Question> findByBookIdOrderByCreatedAtDesc(Pageable pageable, Long bookId);

    // 제목으로 검색하는 메서드
    Page<Question> findByBookIdAndQuestionContainingOrderByCreatedAtDesc(Long bookId, String title, Pageable pageable);

    // 최신순으로 조회 (내가 푼 문제 제외 전체 조회를 위한 메소드)
    List<Question> findByBookIdOrderByCreatedAtDesc(Long bookId);

}

```
</details>

<details>
<summary> UserBookRepository.java </summary>

``` java
package com.dodream.book.repository;

import com.dodream.book.entity.Question;
import com.dodream.book.entity.UserBook;
import java.util.List;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

@Repository
public interface UserBookRepository extends JpaRepository<UserBook, Long> {

    // 문제 ID로 삭제
    void deleteByQuestionId(Question question);
}

```
</details>

<details>
<summary> QuestionServiceImpl.java </summary>

``` java
package com.dodream.book.service;

import com.dodream.book.domain.AddToMyBooksRequest;
import com.dodream.book.domain.AddToMyBooksResponse;
import com.dodream.book.domain.EvaluationResponse;
import com.dodream.book.domain.QuestionRequest;
import com.dodream.book.domain.QuestionResponse;
import com.dodream.book.domain.QuestionListResponse;
import com.dodream.book.entity.Book;
import com.dodream.book.entity.Question;
import com.dodream.book.entity.UserAnswer;
import com.dodream.book.entity.UserBook;
import com.dodream.book.repository.BookRepository;
import com.dodream.book.repository.QuestionRepository;
import com.dodream.book.repository.UserAnswerRepository;
import com.dodream.book.repository.UserBookRepository;
import com.dodream.common.exception.BaseException;
import com.dodream.common.exception.ErrorCode;
import com.dodream.study.repository.StudyUserAnswerRepository;
import com.dodream.user.entity.User;
import java.util.ArrayList;
import java.util.HashSet;
import java.util.List;
import java.util.Optional;
import java.util.Set;
import java.util.stream.Collectors;
import lombok.RequiredArgsConstructor;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.PageImpl;
import org.springframework.data.domain.Pageable;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
@RequiredArgsConstructor
public class QuestionServiceImpl implements QuestionService {
    private final QuestionRepository questionRepository;
    private final BookRepository bookRepository;
    private final UserBookRepository userBookRepository;
    private final UserAnswerRepository userAnswerRepository;
    private final StudyUserAnswerRepository studyUserAnswerRepository;

    // 문제 전체 조회
    @Override
    @Transactional(readOnly = true)
    public Page<QuestionListResponse> getQuestions(Pageable pageable, Long bookId, User user) {
        // 최신순으로 문제 조회
        Page<Question> questions = questionRepository.findByBookIdOrderByCreatedAtDesc(pageable, bookId);

        // 사용자가 푼 문제 ID 목록 수집
        Set<Long> answeredQuestionIds = new HashSet<>();

        // 로그인한 사용자가 평가한 문제에 대한 정보를 포함
        List<QuestionListResponse> questionResponses = questions.getContent().stream()
            .map(question -> {
                EvaluationResponse evaluationResponse = null;

                if (user != null) {
                    // 사용자가 푼 문제에 대한 평가 정보를 가져옵니다.
                    Optional<UserAnswer> userAnswer = userAnswerRepository.findByUserAndQuestion(user, question);
                    if (userAnswer.isPresent()) {
                        // 사용자가 해당 문제에 대해 평가한 정보가 있으면 포함
                        evaluationResponse = new EvaluationResponse(
                            userAnswer.get().getEvaluation().getEvaluation(), // 평가 내용
                            userAnswer.get().getUser().getId(), // 평가한 사용자 ID
                            userAnswer.get().getCreatedAt() // 평가한 날짜
                        );
                    }
                }

                // QuestionListResponse 객체 생성하여 반환
                return QuestionListResponse.builder()
                    .id(question.getId())
                    .question(question.getQuestion())
                    .createdAt(question.getCreatedAt())
                    .evaluation(evaluationResponse) // 평가 정보 포함
                    .build();
            })
            .collect(Collectors.toList());

        // Page 객체 반환 (페이징 처리)
        return new PageImpl<>(questionResponses, pageable, questions.getTotalElements());
    }

    // 내가 푼 문제 제외하고 조회
    @Override
    @Transactional(readOnly = true)
    public Page<QuestionListResponse> getQuestionsExceptMy(Pageable pageable, Long bookId, User user) {
        // 1. 사용자가 푼 문제 목록을 가져옵니다.
        List<Long> answeredQuestionIds = userAnswerRepository.findByUserIdOrderByCreatedAtDesc(user.getId()).stream()
            .map(userAnswer -> userAnswer.getQuestion().getId())
            .toList();

        // 2. 문제 조회 (최신순으로 전체 조회 - Pageable 없이)
        List<Question> allQuestions = questionRepository.findByBookIdOrderByCreatedAtDesc(bookId);

        // 3. 내가 푼 문제를 제외한 목록 생성
        List<Question> filteredQuestions = allQuestions.stream()
            .filter(question -> !answeredQuestionIds.contains(question.getId()))
            .collect(Collectors.toList());

        // 4. 페이지 처리 (필터링된 문제에 대해서만 페이징 처리)
        int start = (int) pageable.getOffset();
        int end = Math.min((start + pageable.getPageSize()), filteredQuestions.size());
        List<Question> pagedQuestions = filteredQuestions.subList(start, end);

        // 5. 필터링된 문제에서 해당 페이지에 맞는 문제를 가져옴 (Page 객체 반환을 위해)
        List<QuestionListResponse> questionResponses = pagedQuestions.stream()
            .map(question -> {
                EvaluationResponse evaluationResponse = null;

                // 로그인한 유저의 평가 정보가 있으면 포함
                Optional<UserAnswer> userAnswer = userAnswerRepository.findByUserAndQuestion(user, question);
                if (userAnswer.isPresent()) {
                    evaluationResponse = new EvaluationResponse(
                        userAnswer.get().getEvaluation().getEvaluation(),
                        userAnswer.get().getUser().getId(),
                        userAnswer.get().getCreatedAt()
                    );
                }

                return QuestionListResponse.builder()
                    .id(question.getId())
                    .question(question.getQuestion())
                    .createdAt(question.getCreatedAt())
                    .evaluation(evaluationResponse)
                    .build();
            })
            .collect(Collectors.toList());

        // 필터링된 문제들의 총 개수와 페이징 정보를 이용해서 PageImpl 반환
        return new PageImpl<>(questionResponses, pageable, filteredQuestions.size());
    }

    // 문제 개별 조회
    @Override
    @Transactional(readOnly = true)
    public QuestionResponse getOneQuestion(Long id, Long questionId) {
        // 문제집 확인
        Book book = bookRepository.findById(id)
            .orElseThrow(() -> new BaseException(ErrorCode.BOOK_NOT_FOUND));

        // 문제 확인
        Question question = questionRepository.findById(questionId)
            .orElseThrow(() -> new BaseException(ErrorCode.QUESTION_NOT_FOUND));

        return QuestionResponse
            .builder()
            .id(question.getId())
            .question(question.getQuestion())
            .modelAnswer(question.getModelAnswer())
            .createdAt(question.getCreatedAt())
            .build();
    }

    // 문제 생성하기
    @Override
    @Transactional
    public QuestionResponse addQuestion(Long id, User user, QuestionRequest questionRequest) {
        // 문제집 확인
        Book book = bookRepository.findById(id)
            .orElseThrow(() -> new BaseException(ErrorCode.BOOK_NOT_FOUND));

        // 문제집 소유자 확인
        if (!book.getUser().getId().equals(user.getId())) {
            throw new BaseException(ErrorCode.ACCESS_DENIED);
        }

        // 문제 저장
        Question question = Question.builder()
            .question(questionRequest.getQuestion())
            .modelAnswer(questionRequest.getModelAnswer())
            .book(book)
            .build();
        Question savedQuestion = questionRepository.save(question);

        return QuestionResponse
            .builder()
            .id(savedQuestion.getId())
            .bookId(book.getId())
            .question(savedQuestion.getQuestion())
            .modelAnswer(savedQuestion.getModelAnswer())
            .createdAt(savedQuestion.getCreatedAt())
            .build();
    }

    // 문제 수정
    @Override
    @Transactional
    public QuestionResponse updateQuestion(Long bookId, Long questionId, QuestionRequest updateRequest, User user) {
        // 문제집 확인
        Book book = bookRepository.findById(bookId)
            .orElseThrow(() -> new BaseException(ErrorCode.BOOK_NOT_FOUND));

        // 문제 확인
        Question question = questionRepository.findById(questionId)
            .orElseThrow(() -> new BaseException(ErrorCode.QUESTION_NOT_FOUND));

        // 문제집 소유자 확인
        if (!book.getUser().getId().equals(user.getId())) {
            throw new BaseException(ErrorCode.ACCESS_DENIED);
        }

        // 수정할 내용 적용
        String newQuestion = updateRequest.getQuestion();
        String newModelAnswer = updateRequest.getModelAnswer();

        question.updateQuestion(
            newQuestion != null ? newQuestion : question.getQuestion(),
            newModelAnswer != null ? newModelAnswer : question.getModelAnswer()
        );

        return QuestionResponse.builder()
            .id(question.getId())
            .bookId(book.getId())
            .question(question.getQuestion())
            .modelAnswer(question.getModelAnswer())
            .createdAt(question.getCreatedAt())
            .build();
    }

    // 문제 삭제
    @Override
    @Transactional
    public void deleteQuestion(Long id, Long questionId, User user) {
        // 문제집 확인
        Book book = bookRepository.findById(id)
            .orElseThrow(() -> new BaseException(ErrorCode.BOOK_NOT_FOUND));

        // 문제집 소유자 확인
        if (!book.getUser().getId().equals(user.getId())) {
            throw new BaseException(ErrorCode.ACCESS_DENIED);
        }

        // 문제 확인
        Question question = questionRepository.findById(questionId)
            .orElseThrow(() -> new BaseException(ErrorCode.QUESTION_NOT_FOUND));

        studyUserAnswerRepository.deleteByUserAnswerId(questionId);
        userAnswerRepository.deleteByQuestionId(questionId);
        userBookRepository.deleteByQuestionId(question);
        questionRepository.delete(question);
    }

    // 문제를 내 문제집에 추가
    @Override
    @Transactional
    public AddToMyBooksResponse addQuestionToBooks(Long id, Long questionId,
        AddToMyBooksRequest request, User user) {
        List<Long> targetBooks = request.getBookIds();
        List<Long> addedBooks = new ArrayList<>();

        for (Long bookId : targetBooks) {
            boolean added = addQuestionToBook(bookId, questionId, user);
            if (added) {
                addedBooks.add(bookId);
            }
        }

        return AddToMyBooksResponse.builder()
            .questionId(questionId)
            .addedToBooks(addedBooks)
            .userId(user.getId())
            .build();
    }

    private boolean addQuestionToBook(Long bookId, Long questionId, User user) {
        try {

            // 문제집 확인
            Book book = bookRepository.findById(bookId)
                .orElseThrow(() -> new BaseException(ErrorCode.BOOK_NOT_FOUND));

            // 문제 확인
            Question originalQuestion = questionRepository.findById(questionId)
                .orElseThrow(() -> new BaseException(ErrorCode.QUESTION_NOT_FOUND));

            // 새로운 문제 생성
            Question newQuestion = Question.builder()
                .question(originalQuestion.getQuestion())
                .modelAnswer(originalQuestion.getModelAnswer())
                .book(book) // 새로 생성되는 문제는 해당 문제집에 연결
                .build();

            // 새로운 문제 저장
            Question savedQuestion = questionRepository.save(newQuestion);

            // UserBook 엔티티 생성
            UserBook userBook = UserBook.builder()
                .user(user) // 현재 사용자
                .book(book)
                .questionId(savedQuestion) // 새로 생성된 문제 설정
                .build();

            // UserBook 저장
            userBookRepository.save(userBook);

            return true; // 성공적으로 추가되면 true 반환
        } catch (Exception e) {
            return false; // 실패하면 false 반환
        }
    }

    // 문제 제목으로 검색하기
    @Override
    @Transactional(readOnly = true)
    public Page<QuestionListResponse> searchQuestions(Long bookId, String keyword, Pageable pageable) {
        Page<Question> questions = questionRepository.findByBookIdAndQuestionContainingOrderByCreatedAtDesc(bookId, keyword, pageable);

        return questions.map(question -> QuestionListResponse.builder()
            .id(question.getId())
            .question(question.getQuestion())
            .createdAt(question.getCreatedAt())
            .build());
    }

}

```
</details>

---

### 💻 문제 풀기 + 문제 푼 이후의 동작 code
<details>
<summary> UserAnswerController.java </summary>

``` java
package com.dodream.book.controller;

import com.dodream.book.domain.AddToStudiesRequest;
import com.dodream.book.domain.AnswerDetailsResponse;
import com.dodream.book.domain.EvaluationRequest;
import com.dodream.book.domain.UserAnswerRequest;
import com.dodream.book.domain.UserAnswerResponse;
import com.dodream.book.service.UserAnswerService;
import com.dodream.user.entity.User;
import lombok.RequiredArgsConstructor;
import org.springframework.http.ResponseEntity;
import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PatchMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/api/books")
@RequiredArgsConstructor
public class UserAnswerController {
    private final UserAnswerService userAnswerService;

    // 문제 풀기
    // 만약 문제를 다시 푸는 경우 해당 answer와 evaluation이 다시 업데이트 되도록 구현 완료
    @PostMapping("/{id}/questions/{questionId}/answer")
    public ResponseEntity<UserAnswerResponse> solveQuestion(
        @PathVariable("id") Long id,
        @PathVariable("questionId") Long questionId,
        @AuthenticationPrincipal User user,
        @RequestBody UserAnswerRequest userAnswerRequest) {
        UserAnswerResponse response = userAnswerService.solveQuestion(id, questionId, user, userAnswerRequest);
        return ResponseEntity.ok(response);
    }

    // 문제 평가하기
    @PatchMapping("/{id}/questions/{questionId}/answer/{answerId}")
    public ResponseEntity<UserAnswerResponse> evaluateAnswer(
        @PathVariable("id") Long id,
        @PathVariable("questionId") Long questionId,
        @PathVariable("answerId") Long answerId,
        @RequestBody EvaluationRequest evaluationRequest) {

        UserAnswerResponse response = userAnswerService.evaluateAnswer(answerId, evaluationRequest.getEvaluation());
        return ResponseEntity.ok(response);
    }

    // 문제 풀고 문제 조회 (문제+모범답안+내답안)
    @GetMapping("/{id}/questions/{questionId}/answer/{answerId}")
    public ResponseEntity<AnswerDetailsResponse> getAnswerDetails(
        @PathVariable("id") Long bookId,
        @PathVariable("questionId") Long questionId,
        @PathVariable("answerId") Long answerId,
        @AuthenticationPrincipal User user) {

        AnswerDetailsResponse response = userAnswerService.getAnswerDetails(bookId, questionId, answerId, user);
        return ResponseEntity.ok(response);
    }

    // 문제 푼 뒤, 내가 참여하는 스터디에 추가하기
    @PostMapping("/{id}/questions/{questionId}/studies")
    public ResponseEntity<Void> addQuestionToMyStudies(
        @PathVariable("id") Long id,
        @AuthenticationPrincipal User user,
        @PathVariable("questionId") Long questionId,
        @RequestBody AddToStudiesRequest addToStudiesRequest // 선택한 스터디 ID 리스트
    ) {
        userAnswerService.addQuestionToMyStudies(user, questionId, addToStudiesRequest.getStudyIds());
        return ResponseEntity.ok().build();
    }
}
```
</details>

 
<details>
<summary> UserAnswerRepository.java </summary>

``` java
package com.dodream.book.repository;

import com.dodream.book.entity.Question;
import com.dodream.book.entity.UserAnswer;
import com.dodream.book.enumtype.Evaluation;
import com.dodream.study.domain.StudyUserQueAnswerResponse;
import com.dodream.user.entity.User;
import java.util.List;
import java.util.Optional;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import org.springframework.stereotype.Repository;

@Repository
public interface UserAnswerRepository extends JpaRepository<UserAnswer, Long> {
    
    // 사용자가 푼 문제 목록
    Page<UserAnswer> findByUserIdOrderByCreatedAtDesc(Long userId, Pageable pageable);

    // 사용자가 푼 문제 목록
    List<UserAnswer> findByUserIdOrderByCreatedAtDesc(Long userId);

    // 사용자가 푼 평가별 문제 목록
    Page<UserAnswer> findByUserIdAndEvaluationOrderByCreatedAtDesc(Long userId,
        Evaluation evaluation, Pageable pageable);

    // 기존에 사용자가 문제를 풀었었는지 체크
    UserAnswer findByUserIdAndQuestionId(Long id, Long questionId);

    // 사용자가 특정 질문에 대해 제출한 답변 조회
    Optional<UserAnswer> findByUserAndQuestion(User user, Question question);

    // 사용자가 푼 문제의 평가 목록 조회 (질문 ID 목록을 기반으로)
    List<UserAnswer> findByUserIdAndQuestionIdIn(Long userId, List<Long> questionIds);

    // 문제 ID로 삭제
    void deleteByQuestionId(Long questionId);

    // 스터디방에 추가된 문제 조회
    @Query("SELECT new com.dodream.study.domain.StudyUserQueAnswerResponse("
        + "sua.id, q.id, q.question, ua.user.id, q.modelAnswer, ua.user.username, ua.user.profileImage, ua.evaluation, ua.createdAt) " +
        "FROM StudyUserAnswer sua " +
        "JOIN sua.userAnswer ua " +
        "JOIN ua.question q " +
        "LEFT JOIN ua.user u " +
        "WHERE sua.study.id = :studyId ORDER BY sua.createdAt DESC ")
    Page<StudyUserQueAnswerResponse> findStudyUserAnswers(Pageable pageable,
        @Param("studyId") Long studyId);

    // 스터디방에서 내가 푼 문제 조회
    @Query("SELECT new com.dodream.study.domain.StudyUserQueAnswerResponse("
        + "sua.id, q.id, q.question, ua.user.id, q.modelAnswer, ua.user.username, ua.user.profileImage, ua.evaluation, ua.createdAt) " +
        "FROM StudyUserAnswer sua " +
        "JOIN sua.userAnswer ua " +
        "JOIN ua.question q " +
        "LEFT JOIN ua.user u " +
        "WHERE sua.study.id = :studyId AND ua.user = :user ORDER BY sua.createdAt DESC")
    Page<StudyUserQueAnswerResponse> findStudyMyUserAnswers(Pageable pageable,
        @Param("studyId") Long studyId,
        @Param("user") User user);

    // 스터디방에서 내가 풀지 않은 문제 조회
    @Query("SELECT new com.dodream.study.domain.StudyUserQueAnswerResponse("
        + "sua.id, q.id, q.question, ua.user.id, q.modelAnswer, ua.user.username, ua.user.profileImage, ua.evaluation, ua.createdAt) " +
        "FROM StudyUserAnswer sua " +
        "JOIN sua.userAnswer ua " +
        "JOIN ua.question q " +
        "LEFT JOIN ua.user u " +
        "WHERE sua.study.id = :studyId AND ua.user != :user ORDER BY sua.createdAt DESC")
    Page<StudyUserQueAnswerResponse> findStudyOtherUserAnswers(Pageable pageable,
        @Param("studyId") Long studyId,
        @Param("user") User user);

    @Query("SELECT new com.dodream.study.domain.StudyUserQueAnswerResponse("
        + "sua.id, q.id, q.question, ua.user.id, q.modelAnswer, ua.user.username, "
        + "ua.user.profileImage, ua.evaluation, ua.createdAt) " +
        "FROM StudyUserAnswer sua " +
        "JOIN sua.userAnswer ua " +
        "JOIN ua.question q " +
        "WHERE sua.study.id = :studyId " +
         "AND (q.question LIKE %:keyword% OR q.modelAnswer LIKE %:keyword%) ORDER BY sua.createdAt DESC")
    Page<StudyUserQueAnswerResponse> searchStudyUserAnswers(Pageable pageable,
        @Param("studyId") Long studyId,
        @Param("keyword") String keyword);

}
```
</details>

<details>
<summary> UserAnswerServiceImpl.java </summary>

``` java
package com.dodream.book.service;

import com.dodream.book.domain.AnswerDetailsResponse;
import com.dodream.book.domain.UserAnswerRequest;
import com.dodream.book.domain.UserAnswerResponse;
import com.dodream.book.entity.Question;
import com.dodream.book.entity.UserAnswer;
import com.dodream.book.enumtype.Evaluation;
import com.dodream.book.repository.QuestionRepository;
import com.dodream.book.repository.UserAnswerRepository;
import com.dodream.common.exception.BaseException;
import com.dodream.common.exception.ErrorCode;
import com.dodream.study.entity.Study;
import com.dodream.study.entity.StudyUserAnswer;
import com.dodream.study.repository.StudyRepository;
import com.dodream.study.repository.StudyUserAnswerRepository;
import com.dodream.user.entity.User;
import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.List;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
@RequiredArgsConstructor
public class UserAnswerServiceImpl implements UserAnswerService{
    private final UserAnswerRepository userAnswerRepository;
    private final QuestionRepository questionRepository;
    private final StudyRepository studyRepository;
    private final StudyUserAnswerRepository studyUserAnswerRepository;

    // 문제 풀기
    @Override
    @Transactional
    public UserAnswerResponse solveQuestion(Long bookId, Long questionId, User user, UserAnswerRequest userAnswerRequest) {
        // 문제 확인
        Question question = questionRepository.findById(questionId)
            .orElseThrow(() -> new BaseException(ErrorCode.QUESTION_NOT_FOUND));

        // 기존 답안 확인
        UserAnswer existingAnswer = userAnswerRepository.findByUserIdAndQuestionId(user.getId(), questionId);

        if (existingAnswer != null) {
            // 기존 답안이 있을 경우 업데이트
            existingAnswer.updateAnswer(userAnswerRequest.getAnswer(), Evaluation.EVALUATION_BEFORE);
        } else {
            // 사용자 답안 저장
            UserAnswer userAnswer = UserAnswer.builder()
                .user(user)
                .question(question)
                .answer(userAnswerRequest.getAnswer())
                .evaluation(Evaluation.EVALUATION_BEFORE)  // 기본값 설정
                .build();

            existingAnswer = userAnswerRepository.save(userAnswer);
        }

        // UserAnswerResponse 반환
        return UserAnswerResponse.builder()
            .id(existingAnswer.getId())
            .userId(existingAnswer.getUser().getId() != null ? existingAnswer.getUser().getId() : user.getId())
            .questionId(existingAnswer.getQuestion().getId())
            .answer(existingAnswer.getAnswer())
            .evaluation(String.valueOf(existingAnswer.getEvaluation()))
            .build();
    }

    // 문제 평가하기
    @Override
    @Transactional
    public UserAnswerResponse evaluateAnswer(Long answerId, String evaluationRequest) {
        // 답안 확인
        UserAnswer userAnswer = userAnswerRepository.findById(answerId)
            .orElseThrow(() -> new BaseException(ErrorCode.QUESTION_NOT_FOUND));

        // 문자열을 Enum으로 변환
        Evaluation evaluation;
        try {
            evaluation = Evaluation.valueOf(evaluationRequest);
        } catch (IllegalArgumentException e) {
            throw new BaseException(ErrorCode.INVALID_EVALUATION);
        }

        // 평가하기 전인지 확인
        if (evaluation == Evaluation.EVALUATION_BEFORE) {
            throw new BaseException(ErrorCode.INVALID_EVALUATION);
        }

        // 평가 업데이트
        userAnswer.updateEvaluation(evaluation);

        return UserAnswerResponse.builder()
            .id(userAnswer.getId())
            .userId(userAnswer.getUser().getId())
            .questionId(userAnswer.getQuestion().getId())
            .answer(userAnswer.getAnswer())
            .evaluation(userAnswer.getEvaluation().getEvaluation())
            .build();
    }

    // 문제 제출 이후 답변 페이지 (질문+모범답안+내답안)
    @Override
    @Transactional(readOnly = true)
    public AnswerDetailsResponse getAnswerDetails(Long bookId, Long questionId, Long answerId, User user) {
        // 문제 확인
        Question question = questionRepository.findById(questionId)
            .orElseThrow(() -> new BaseException(ErrorCode.QUESTION_NOT_FOUND));

        // 사용자 답안 확인
        UserAnswer userAnswer = userAnswerRepository.findById(answerId)
            .orElseThrow(() -> new BaseException(ErrorCode.ANSWER_NOT_FOUND));

        // 사용자가 작성한 답안인지 확인
        if (!userAnswer.getUser().getId().equals(user.getId())) {
            throw new BaseException(ErrorCode.ACCESS_DENIED);
        }

        // 모범답안
        String modelAnswer = question.getModelAnswer();

        // AnswerDetailsResponse 생성
        return AnswerDetailsResponse.builder()
            .question(question.getQuestion()) // 질문 내용
            .modelAnswer(modelAnswer) // 모범답안
            .userAnswer(userAnswer.getAnswer()) // 사용자가 작성한 답안
            .build();
    }

    // 문제 제출 이후 내가 참여하는 스터디에 추가하기
    @Override
    @Transactional
    public void addQuestionToMyStudies(User user, Long questionId, List<Long> studyIds) {
        // 문제 확인
        Question question = questionRepository.findById(questionId)
            .orElseThrow(() -> new BaseException(ErrorCode.QUESTION_NOT_FOUND));

        // 사용자 답변을 가져옴
        UserAnswer userAnswer = userAnswerRepository.findByUserAndQuestion(user, question)
            .orElseThrow(() -> new BaseException(ErrorCode.USER_ANSWER_NOT_FOUND));

        List<StudyUserAnswer> studyUserAnswers = new ArrayList<>();

        for (Long studyId : studyIds) {
            Study study = studyRepository.findById(studyId)
                .orElseThrow(() -> new BaseException(ErrorCode.STUDY_NOT_FOUND));

            // StudyUserAnswer 객체 생성
            StudyUserAnswer studyUserAnswer = StudyUserAnswer.builder()
                .userAnswer(userAnswer) // UserAnswer 객체 설정
                .study(study)
                .createdAt(LocalDateTime.now())
                .build();

            studyUserAnswers.add(studyUserAnswer);
        }

        // 모든 StudyUserAnswer 저장
        studyUserAnswerRepository.saveAll(studyUserAnswers);
    }

}
```
</details>

<br/>

## 📌 Study

### ✔️ 스터디 메인 화면


### 💻 code


### ✔️ 스터디 생성


### 💻 code


### ✔️ 내가 푼 문제를 스터디에 추가하기


### 💻 code


### ✔️ 스터디 문제에 댓글 달기


### 💻 code


<br/>

## 📌 MyPage

### ✔️ 스터디 관리자


### 💻 code


### ✔️ 마이페이지, 다른 사용자의 마이페이지


### 💻 code


<br/>

## 📌 Notification


### 알림 기능


### 💻 code


<br/>

## 👨🏻‍🔧 그 외 활용한 기술들


### ⚠️ 예외 처리


### 💻 code


### 🧪 테스트 코드


### 💻 code

