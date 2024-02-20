# 🧇순환참조 해결 : Facade patten
### 1. 도입 배경
* Service단에서 하나의 Repository만 주입받아 사용하도록 설계
  - 다른 도메인의 작업이 필요할 때 해당 도메인의 Service를 주입 받아 사용
* 순환참조 발생
---
### 2. Facade patten
* 서브클래스들의 공통적인 기능을 정의하는 상위 인터페이스를 제공하는 패턴
  - ex)사용자가 **신세계 백화점**에 들어가서 `가전기기`를 구매하거나 `식료품`을 구매하거나 `식사`를 하거나 `영화`를 관람하는 등 다양한 **서비스**를 이용할 수 있음
#### 1. 요약
| 장점 | 단점 |
|:---:|:---:|
| 서브 클래스 사이의 결합도 낮춤 | Facade 클래스가 모든 하위시스템(=서브클래스)에 대한 의존성을 지님 |
| 코드 재사용성 증가 | Facade 클래스 책임 비대 |
| 코드의 가독성 및 유지보수성 향상 | Facade 클래스 자체의 복잡성 증가 |
| 쉬운 사용 |  |

#### 2. 채택 포인트
* 현재 설계의 변경없이 적용할 수 있음
* 순환참조 해결
---

>### 관련 고민
[Service Layer는 몇 개의 Repository를 주입받아야하는가?](https://github.com/BMDK9/TestyPie/wiki/%ED%98%95%EC%8B%9D%EA%B3%BC-%ED%9A%A8%EC%9C%A8%EC%97%90-%EB%8C%80%ED%95%98%EC%97%AC#service-layer%EB%8A%94-%EB%AA%87-%EA%B0%9C%EC%9D%98-repository%EB%A5%BC-%EC%A3%BC%EC%9E%85%EB%B0%9B%EC%95%84%EC%95%BC%ED%95%98%EB%8A%94%EA%B0%80)

---

>### 적용 코드

* 컨트롤러
```
@RestController
@RequestMapping("/api")
@RequiredArgsConstructor
public class CommentController {

  private final CommentMatcherService commentMatcherService;

  @PostMapping("/category/{parentCategoryName}/{childCategoryId}/products/{productId}/comments")
  public ResponseEntity<CreateCommentResponseDTO> createComment(
      @PathVariable Long productId,
      @Valid @RequestBody CreateCommentRequestDTO req,
      @AuthenticationPrincipal UserDetailsImpl userDetails,
      @PathVariable Long childCategoryId,
      @PathVariable String parentCategoryName) {

    CreateCommentResponseDTO res =
        commentMatcherService.productComment(
            productId, req, userDetails.getUser(), childCategoryId, parentCategoryName);

    return ResponseEntity.ok(res);
  }
```

* Facade 클래스
```
@Service
@Transactional
@RequiredArgsConstructor
public class CommentMatcherService {

  private final CommentService commentService;
  private final ProductService productService;
  private final CategoryService categoryService;

  public CreateCommentResponseDTO productComment(
      Long productId,
      CreateCommentRequestDTO req,
      User user,
      Long childCategoryId,
      String parentCategoryName) {

    CategoryAndProduct result =
        CheckCategoryAndProduct(productId, childCategoryId, parentCategoryName);

    return commentService.createComment(result.category(), result.product(), user, req);
  }
```

* 서브 클래스
```
@Service
@Transactional
@RequiredArgsConstructor
public class CommentService {

  private final CommentRepository commentRepository;

  public CreateCommentResponseDTO createComment(
      Category category, Product product, User user, CreateCommentRequestDTO req) {

    if (category.getId().equals(product.getCategory().getId())) {
      Comment comment =
          Comment.builder()
              .user(user)
              .content(req.content())
              .commentLikeCnt(DEFAULT_COMMENT_LIKE_CNT)
              .product(product)
              .build();

      Comment saveComment = commentRepository.save(comment);

      return CreateCommentResponseDTO.of(saveComment);
    } else {
      throw new GlobalExceptionHandler.CustomException(ErrorCode.SELECT_COMMENT_NOT_MATCH_ORIGIN);
    }
  }
```