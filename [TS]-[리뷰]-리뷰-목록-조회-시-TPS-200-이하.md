## **✅ 문제 상황**
- 리뷰 목록 조회 시 TPS가 200 이하

## **🧐 원인 분석**

- user 서버에서 feign client  통신 응답값인 `List<GetNicknameResponseDto>` 를 파싱하는 과정이 오래 걸림 

## **🔑 해결 방안**

### **`List<GetNicknameResponseDto>` 응답 타입을 `Map<Long, String>`으로 변경**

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