## **✅ 문제 상황**
- 리뷰 목록 조회 시 List 탐색으로 TPS 200 이하로 떨어지는 현상 발생

## **🧐 원인 분석**

- user 서버에서 feign client 통신 응답값인 `List<GetNicknameResponseDto>`에서 각 리뷰마다 nickname을 필터링하는 과정이 오래 걸림
- List는 탐색 시 O(n) 시간 복잡도를 가지므로 nickname을 찾기 위해 List를 반복 탐색하는 방식은 성능 저하로 이어짐

## **🔑 해결 방안**

### **`List<GetNicknameResponseDto>` 응답 타입을 `Map<Long, String>`으로 변경**
- 응답 타입을 O(1)의 시간 복잡도를 가지는 Map 자료구조로 변경

- **User 서버 코드** 

**`변경 전`**

```java
    @Override
    public List<GetNicknameResponseDto> getNicknamesByUserIds(GetNicknamesRequestDto requestDto) {

        return userRepository.findNicknamesByUserIdsAndIsDeletedFalse(requestDto.userIds());
    }
```

**`변경 후`**

```java
  @Override
  public Map<Long, String> getNicknamesByUserIds(GetNicknamesRequestDto requestDto) {
    return userRepository.findNicknamesByUserIdsAndIsDeletedFalse(requestDto.userIds()).stream()
        .collect(Collectors.toMap(
            GetNicknameResponseDto::userId,
            GetNicknameResponseDto::nickname));
  }
```

- **Review 서버 코드** 

**`변경 전`**

```java
Page<Review> reviews = reviewRepository.findAllReviewByPageAndSortAndSearch(
        performanceId, pageable, title, content);

    List<Long> userIds = reviews.getContent().stream().map(Review::getUserId).toList();

    List<UserNicknameInfoDto> nicknames = reviewClient.getUserNicknameList(userIds);

    Page<ReviewResponseDto> reviewDtos = reviews.map(review -> {
      String nickname = nicknames.stream()
          .filter(nicknameInfo -> review.getUserId() == nicknameInfo.userId())
          .findFirst()
          .map(UserNicknameInfoDto::nickname)
          .orElse(null);
      return ReviewResponseDto.fromEntity(review, nickname);
    });
```

**`변경 후`**

```java
Page<Review> reviews = reviewRepository.findAllReviewByPageAndSortAndSearch(performanceId, pageable, title, content);

List<Long> userIds = reviews.getContent().stream().map(Review::getUserId).toList();
Map<Long, String> nicknames = reviewClient.getUserNicknameList(userIds);

Page<ReviewResponseDto> reviewDtos = reviews.map(review -> {
String nickname = nicknames.get(review.getUserId());
return ReviewResponseDto.fromEntity(review, nickname);
});
```

### ✨결론

**`변경 전`**
![image (3)](https://github.com/user-attachments/assets/ea60096d-eaf1-4bde-bf61-19f68e10c511)

**`변경 후`**
![image (4)](https://github.com/user-attachments/assets/1aba6192-8223-4164-ab86-7975b72e15a5)