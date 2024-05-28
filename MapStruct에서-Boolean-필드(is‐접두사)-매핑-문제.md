## Mapstruct에서 is-접두사를 가진 boolean형 값 변경 적용 X

### Problem

- is접두사가 붙은 변수명(`isDeleted`, `isChallenge`)을 가진 boolean형은 mapper 적용이 되지 않아, 해당 값들에 대한 값 변경이 이루어지지 않는 사실을 발견

### Cause

- lombok의 @Getter 어노테이션에서 primitive boolean filed 생성시 ‘is-’로 생성
- 자바빈 표준 규약(JavaBean Specific ation)에 따른 관례에 따라,
    - property가 boolean 타입일 때, getter 메서드의 이름을 “is”로 시작하도록 권장

### Solution

1. 변수명 변경(is-접두사 사용하지 않기)
    - `isDeleted` → `deleted`
    - `isChallenge` → `challenge`
2. @Mapping 어노테이션 적용
    - `@Mapping(target = "isDeleted", source = "articleRequest.deleted")`
    - `@Mapping(target = "isChallenge", source = "articleRequest.challenge")`
3. lombok의 @Getter  설정 변경

---

### 참고자료

[Boolean에 is 붙이지 마세요!](https://medium.com/@baejae/boolean에-is-붙이지-마세요-7b717246d942)