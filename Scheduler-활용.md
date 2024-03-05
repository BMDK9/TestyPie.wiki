>### 관련 고민
[DB의 효율적 사용, 최적화는 어떤 것인가?](https://github.com/BMDK9/TestyPie/wiki/%ED%98%95%EC%8B%9D%EA%B3%BC-%ED%9A%A8%EC%9C%A8%EC%97%90-%EB%8C%80%ED%95%98%EC%97%AC#db%EC%9D%98-%ED%9A%A8%EC%9C%A8%EC%A0%81-%EC%82%AC%EC%9A%A9-%EC%B5%9C%EC%A0%81%ED%99%94%EB%8A%94-%EC%96%B4%EB%96%A4-%EA%B2%83%EC%9D%B8%EA%B0%80)

---
# 🧇좋아요 Scheduler 활용
### 1. 도입 배경
* 최초 `좋아요(Like)`설계 시 LikeDB를 효율적으로 사용하고자 `좋아요`를 클릭하지 않으면 DB에 저장되지 않도록 설계
* 프론트 구현 과정에서 Like의 상태값을 읽어오는 API가 필요
* `좋아요`를 누른 적 없는 유저는 DB에 존재하지 않아 상태를 불러올 수 없음.
---

### 2. 구현
#### 시도 1 : DB에서 찾아보고 없으면 like 엔티티를 하나 만듦
```
  private CommentLike saveCommentLike(Comment comment, User user) {

    CommentLike commentLike =
        CommentLike.builder()
            .user(user)
            .comment(comment)
            .isCommentLiked(DEFAULT_COMMENT_LIKE)
            .build();

    return commentLikeRepository.save(commentLike);
  }

  private CommentLike getCommentLikeOrElseCreateCommentLike(User user, Comment comment) {

    return commentLikeRepository
        .findByCommentAndUser(comment, user)
        .orElseGet(() -> saveCommentLike(comment, user));
  }

  private CommentAndLike CheckCommentAndLike(Long commentId, User user) {

    Comment comment = commentService.checkComment(commentId);
    CommentLike commentLike = getCommentLikeOrElseCreateCommentLike(user, comment);

    return CommentAndLike.of(comment, commentLike);
  }
```

#### 결과 1 : 정상 작동 하지만 최초 설계 의도가 지켜지지 않음.

#### 시도 2 : scheduler설정, likeDB에 저장된 false(좋아요 취소 혹은 누른적 없음)데이터 삭제
```
  @Transactional
  @Scheduled(cron = "0 0 3 * * *")
  public void productLikeAutoDelete() {

    List<ProductLike> productLikes = productLikeRepository.findAll();

    for (ProductLike isLiked : productLikes) {
      if (!isLiked.getIsProductLiked()) {
        productLikeRepository.delete(isLiked);
      }
    }
  }

```
#### 결과 2 : 외견상 설계의도대로 작동함
---

### 3. 의문점
#### 최초 설계 의도를 지켰을까?
**1. 한정된 `Id`값을 낭비하고 있는 것은 아닌가?**
* `Like Entity`의 id 값은 Long 타입, @GeneratedValue(strategy = GenerationType.IDENTITY) 전략 채택 중
* 게시물 조회 시 자동으로 `Like Entity` 생성
* 오전 3시 false 값의 데이터 삭제
* 단순히 저장된 데이터의 양과 크기를 적게 유지하면 효율적이고 최적화가 잘 된 것일까?
---