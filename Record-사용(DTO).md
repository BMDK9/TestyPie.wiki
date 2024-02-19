# 🧇Record 사용(DTO)
### 1. 도입 배경
* 모든 객체 생성 시 `생성자 Builder 패턴`을 사용하도록 코드 컨벤션 협의
  - 변경가능성 최소화가 주된 목적
* 문제 발생
  - 과도한 `생성자 Builder 패턴` 사용에 대한 의문
  - 휴먼에러
    + `생성자 Builder 패턴` 미사용
* 코드 컨벤션 재논의
---
### 2. Record 사용 DTO 생성 채택
**1. Record 특징**
* @Getter와 @Builder 내장
  - 휴먼에러 최소화
* Record내 필드는 모두 final로 선언
  - 불변성
* 자동 생성 메서드( ex. equals(), hashCode(), toString()등)
  - 장점이자 단점, 자동 생성 메서드로 인해 유연성의 제한

**2. 채택 포인트**
* Record의 태생 목적이 데이터를 저장하기 위함
  - 객체 상태 변경이 필요 없을 시 Record가 더 적합하다고 판단
  - DTO는 불변 객체
* 작업 난이도 개선
  - 자동 생성 메서드
  - 휴먼에러 해결
* 개인적인 이유
  - 계속 `생성자 Builder 패턴`을 사용해왔기에 다른 것을 경험해보고 싶었음
---
> ### 작성 코드
```
public record UpdateProductResponseDTO(
    Long id,
    String title,
    String content,
    Long productLikeCnt,
    String category,
    LocalDateTime modifiedAt,
    LocalDateTime startAt,
    LocalDateTime closedAt) {
  public static UpdateProductResponseDTO of(Product product) {
    return new UpdateProductResponseDTO(
        product.getId(),
        product.getTitle(),
        product.getContent(),
        product.getProductLikeCnt(),
        product.getCategory().getName(),
        product.getModifiedAt(),
        product.getStartedAt(),
        product.getClosedAt());
  }
}
```