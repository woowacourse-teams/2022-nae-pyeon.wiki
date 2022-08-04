#**Pageable과 MVC 패턴에 대한 주관적인 고찰**

```java
import org.springframework.data.domain.Pageable;
```

**Pageable은 Spring Data 기술에 종속적**이다. 다행히 Spring Data JPA에 종속적이진 않아 Spring Data JDBC 등의 기술들에서도 쓸 수 있지만, db 관련 기술임에는 확실하다.
Repository - Service - Controller 구조를 띌 때, Repository에서 Pageable, PageRequest를 쓰는 것은 당연한 것처럼 보인다. 하지만, Service, Controller에서 Pageable에 의존하는 것이 과연 옳은 구조일까? 한 번 생각해보는 시간을 가져보자.

## Pageable을 Controller에서

컨트롤러에서 조회 메서드를 페이징 기법을 적용해서 사용하는 방법에는 두 가지가 있을 듯하다.

### 1\. PageRequest를 Controller에서 아예 사용하지 않고 page, size를 Service에 넘겨주기
```java
 @GetMapping("/me/rollingpapers/received")
public ResponseEntity<ReceivedRollingpapersResponseDto> findReceivedRollingpapers(
        @AuthenticationPrincipal @Valid final LoginMemberRequest loginMemberRequest,
        @RequestParam("page") final Integer page,
        @RequestParam("count") final int count
) {
    return ResponseEntity.ok(
            rollingpaperService.findReceivedRollingpapers(loginMemberRequest.getId(), page, count)
    );
}
```

### 2\. PageRequest를 Controller에서 생성해주어 (또는 직접 받아주어) Service에 넘겨주기
```java
 @GetMapping("/me/rollingpapers/received")
public ResponseEntity<ReceivedRollingpapersResponseDto> findReceivedRollingpapers(
        @AuthenticationPrincipal @Valid final LoginMemberRequest loginMemberRequest,
        final Pageable pageRequest
) {
    return ResponseEntity.ok(
            rollingpaperService.findReceivedRollingpapers(loginMemberRequest.getId(), pageRequest)
    );
}
```

여기서, **PageRequest를 @RequestBody로 넘겨주기에는 Get Method이므로 지양**하는 것이 좋고, @RequestParam 또는 @ModelAttribute로 넘겨주는 것이 나은데, **@ModelAttribute를 생략하고 위와 같이 final Pageable pageRequest을 작성해줄 수 있다.**

**사실 두 방법 모두 괜찮다.**
1번 방법을 선택했다면, Pageable이 DB 관련 기술스택에 종속적이기 때문에 요청/응답을 처리하는 Controller 관심사에 위배되기 때문일 것이고, 2번 방법을 선택했다면 Pageable PageRequest가 요청 중 하나이기 때문에 Controller에 의존하는 것 또한 괜찮다고 생각했기 때문일 것이다.

팀 컨벤션에 따라 맞게 설정하면 될 듯하다. 


## **Pageable을 Service에서**

**Repository에서 Page 타입의 변수를 바로 반환할 수도 있고, 서비스에서 요구하는 정보들을 DTO로 감싸서 반환할 수도 있다**. 후자의 방안을 선택한다면 Pageable을 Repository에서만 의존할 수 있어 Spring Data JPA가 Service에 의존적이지 않게 할 수 있다는 장점이 있다.

하지만 **Spring Data JPA에서 구현체에 의존하지 않은 결과 데이터 값들을 편하게 사용하라고 제공해준 인터페이스까지 서비스에서 사용하지 않는 것이 과연 옳은가?** 하는 생각도 들었다. **인터페이스 같은 고수준 추상화 클래스를 서비스에서 의존하는 것은, Pageable 내부의 구현체 로직에 의존하는 것이 아닌, 결과 데이터를 사용하는 것**이다. 따라서 Spring Data 기술을 아예 갈아치우지 않는 이상 변경의 유연성이 떨어지는 것은 아니라고 생각했기 때문이다.

물론, **기술스택을 아예 갈아치운다면 Service에서 해당 기술을 의존하기 때문에, 그에 대한 변경을 피할 수 없게 된다**. 하지만 특정 기술을 사용하기로 한 순간부터 어느정도의 의존은 불가피하다고 생각되며, **Spring Data의 장점인 반복 줄이기, 편리한 db 관리 로직을 아예 버리면서까지, 기술 스택 변경에 대한 유연함을 챙길 필요는 없다**고 생각한다. 또한, Pageable, Page를 서비스에 사용 및 의존하지 않고 별도로 Repository에서 사용할 DTO를 따로 만들어서 반환하게 할 경우, **해당 설계에 대한 학습 장벽이 높아지고 불필요한 반복이 증가해 오히려 개발자의 피로감을 높인다는 생각**도 든다.

위와 같이 장단점이 확실하게 존재하기도 하고, Repository 추상화 계층과도 관련있는 문제라 생각하여 [해당 discussion](https://github.com/woowacourse-teams/2022-nae-pyeon/discussions/233)와 [해당 이슈](https://github.com/woowacourse-teams/2022-nae-pyeon/issues/36) 에서 정리된 결과대로 적용할 듯하다. 

일단은 Service layer에서 Pageable을 사용하고 Repository에서 Page를 반환하는 것은 괜찮다는 생각이 들어, 프로젝트에서도 Controller에서만 Pageable 의존성을 끊고, Service layer에서는 Pageable을 사용하도록 하고 있다.

---

Pageable과 MVC 패턴 고찰 쪽은 정답이 없는 문제이다. 따라서 팀 컨벤션으로 정하면 될 것 같다.