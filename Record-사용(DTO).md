# 🧇Record 사용(DTO)
    
## 1. 도입 배경
* 모든 객체 생성 시 생성자 Builder 패턴 사용하기로 코드 컨벤션 협의
  - 변경가능성 최소화가 주된 목적
* 부작용 발생
  - 과도한 Builder 패턴 사용에 대한 의문
  - 휴먼에러 발생
    + 생성자 Builder 패턴 미사용
* 코드 컨벤션 재논의

## 2. Record를 활용한 DTO 생성 채택
1. Record 특징
* Record는 @Getter와 @Builder를 내장
  - `휴먼에러` 최소화
* Record내의 필드는 모두 final로 선언
  - 불변성 확보, `휴먼에러` 최소화
* 자동 생성 메서드(ex. equals(), hashCode(), toString() 등)
  - 장점이자 단점, 자동 생성 메서드로 인해 유연성 제한

2. 채택 포인트
* Record는 데이터를 위한 클래스
  - 객체의 상태가 변경될 필요가 없다면 Record 사용으로 불변성을 부여하는 것이 적합하다 판단
* `휴먼에러` 최소화
  - 목적에 부합
* 작업 난이도 개선
  - 필요 메서드 자동화

> ## 예시 코드
```
public record CreateCommentResponseDTO(
    Long id,
    String content,
    Long commentLikeCnt,
    LocalDateTime createdAt,
    LocalDateTime modifiedAt,
    String nickname,
    @JsonIgnore Long productId) {

  public static CreateCommentResponseDTO of(Comment saveComment) {
    return new CreateCommentResponseDTO(
        saveComment.getId(),
        saveComment.getContent(),
        saveComment.getCommentLikeCnt(),
        saveComment.getCreatedAt(),
        saveComment.getModifiedAt(),
        saveComment.getUser().getNickname(),
        saveComment.getProduct().getId());
  }
}
```