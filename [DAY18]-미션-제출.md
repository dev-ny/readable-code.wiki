# 미션 내용
1. @Mock, @MockBean, @Spy, @SpyBean, @InjectMocks 의 차이를 한번 정리해 봅시다.
2. 아래 3개의 테스트가 있습니다. 
내용을 살펴보고, 각 항목을 @BeforeEach, given절, when절에 배치한다면 어떻게 배치하고 싶으신가요?
(@BeforeEach에 올라간 내용은 공통 항목으로 합칠 수 있습니다. ex. 1-1과 2-1을 하나로 합쳐서 @BeforeEach에 배치)

# 1번
## @Mock
- 가짜 객체를 생성하고 호출할 경우 메서드는 기본 값만 반환한다.(return, null, 0 등)
- 실제 메서드가 호출되는 것은 아니다.
## @MockBean
- 기존의 Spring Bean 을 Mock 객체로 대체했다.
## @Spy
- 실제 객체를 감싸서 일부만 Mocking 할 수 있다. 나머지는 실제 메서드의 동작을 따른다.
## @SpyBean
- 기존 Spring Bean 을 Spy 로 대체한 것이다. 실제 동작을 하되 특정 메서드에서는 when 과 doReturn 을 이용하여 우리가 원하는 동작을 지정할 수 있다.
## @InjectMocks
- @Mock 또는 @Spy 로 선언된 객체들을 자동으로 주입해주어 간편하게 의존 관계를 주입할 수 있다.

# 2번
- 게시판 게시물에 달리는 댓글을 담당하는 Service Test
- 댓글을 달기 위해서는 게시물과 사용자가 필요하다. 
- 게시물을 올리기 위해서는 사용자가 필요하다.
```java
// 원문
@BeforeEach 
void setUp() {
    ❓
} 

@DisplayName(""사용자가 댓글을 작성할 수 있다."")
@Test
void writeComment() {
    1-1. 사용자 생성에 필요한 내용 준비
    1-2. 사용자 생성
    1-3. 게시물 생성에 필요한 내용 준비
    1-4. 게시물 생성
    1-5. 댓글 생성에 필요한 내용 준비
    1-6. 댓글 생성

    // given
    ❓

    // when
    ❓

    // then
    검증
}

@DisplayName(""사용자가 댓글을 수정할 수 있다."")
@Test
void updateComment() {
    2-1. 사용자 생성에 필요한 내용 준비
    2-2. 사용자 생성
    2-3. 게시물 생성에 필요한 내용 준비
    2-4. 게시물 생성
    2-5. 댓글 생성에 필요한 내용 준비
    2-6. 댓글 생성
    2-7. 댓글 수정

    // given
    ❓

    // when
    ❓

    // then
    검증
}

@DisplayName(""자신이 작성한 댓글이 아니면 수정할 수 없다."")
@Test
void cannotUpdateCommentWhenUserIsNotWriter() {
    3-1. 사용자1 생성에 필요한 내용 준비
    3-2. 사용자1 생성
    3-3. 사용자2 생성에 필요한 내용 준비
    3-4. 사용자2 생성
    3-5. 사용자1의 게시물 생성에 필요한 내용 준비
    3-6. 사용자1의 게시물 생성
    3-7. 사용자1의 댓글 생성에 필요한 내용 준비
    3-8. 사용자1의 댓글 생성
    3-9. 사용자2가 사용자1의 댓글 수정 시도

    // given
    ❓

    // when
    ❓

    // then
    검증        
}
```
```java
// 문제 풀이
@BeforeEach 
void setUp() {
    // 1-1. 사용자1 생성에 필요한 내용 준비
    // 1-2. 사용자1 생성에 필요한 내용 생성
    // 1-3. 게시물 생성에 필요한 내용 준비
    // 1-4. 게시물 생성에 필요한 내용 생성
} 

@DisplayName(""사용자가 댓글을 작성할 수 있다."")
@Test
void writeComment() {
  
    // given
    1-5. 댓글 생성에 필요한 내용 준비
    

    // when
    1-6. 댓글 생성

    // then
    검증
}

@DisplayName(""사용자가 댓글을 수정할 수 있다."")
@Test
void updateComment() {

    // given
    2-5. 댓글 생성에 필요한 내용 준비
    2-6. 댓글 생성


    // when
    2-7. 댓글 수정

    // then
    검증
}

@DisplayName(""자신이 작성한 댓글이 아니면 수정할 수 없다."")
@Test
void cannotUpdateCommentWhenUserIsNotWriter() {
   
    // given
    3-3. 사용자2 생성에 필요한 내용 준비
    3-4. 사용자2 생성
    3-7. 사용자1의 댓글 생성에 필요한 내용 준비
    3-8. 사용자1의 댓글 생성

    // when
    3-9. 사용자2가 사용자1의 댓글 수정 시도


    // then
    검증        
}
```