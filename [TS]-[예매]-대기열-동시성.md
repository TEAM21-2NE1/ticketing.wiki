## **✅ 문제 상황**

대규모 동시 접속(10000명) 테스트에서 Running Queue의 최대 용량이 10명으로 제한되어 있음에도 불구하고, 실제로는 26명이 들어가는 문제 발생

- Expected: Running Queue 10명
- Actual: Running Queue 26명

<img width="1553" alt="스크린샷 2024-10-23 오전 1 32 42" src="https://github.com/user-attachments/assets/adf420ab-1961-4a21-9617-708a58558085">

``` java
@Override
public void push(User user) {
   if (!available()) {
       throw new OrderException(ExceptionMessage.CAPACITY_EXCEED);
   }
   redisTemplate.opsForHash().putIfAbsent(RUNNING_QUEUE, user.getUserId(), user);
}

@Override
public boolean available() {
   if (size() < MAX_CAPACITY) {
       return true;
   } else {
       return false;
   }
}
```

- **Redis 작업의 원자성 부재**
    - size() 체크와 putIfAbsent() 작업이 분리되어 실행됨
    - 두 작업 사이에 다른 스레드가 개입할 수 있는 가능성 존재
- **동시성 제어 미흡**
    - 여러 스레드가 동시에 available() 체크를 통과할 수 있음
    - size가 9일 때 여러 스레드가 동시에 true를 반환받아 push를 시도하게 됨
    - 결과적으로 MAX_CAPACITY를 초과하는 데이터가 저장됨

## 🔑 해결 방안

```java
@Override
public void push(User user) {
    Boolean result = redisTemplate.execute(new SessionCallback<Boolean>() {
        @Override
        @SuppressWarnings("unchecked")
        public Boolean execute(RedisOperations operations) throws DataAccessException {
            operations.watch(RUNNING_QUEUE);  // 큐 상태 감시 시작

            Long currentSize = operations.opsForHash().size(RUNNING_QUEUE);
            if (currentSize >= MAX_CAPACITY) {
                operations.unwatch();
                throw new OrderException(ExceptionMessage.CAPACITY_EXCEED);
            }

            operations.multi();  // 트랜잭션 시작
            operations.opsForHash().putIfAbsent(RUNNING_QUEUE, user.getUserId(), user);
            List<Object> exec = operations.exec();  // 트랜잭션 실행

            return !exec.isEmpty();
        }
    });

    if (result == null || !result) {
        throw new OrderException(ExceptionMessage.CAPACITY_EXCEED);
    }
}
```

### Redis Transaction 활용

- WATCH-MULTI-EXEC 패턴 적용
- 큐의 상태가 변경되면 트랜잭션이 자동으로 실패

### 원자성 보장

- 크기 체크와 데이터 추가를 하나의 트랜잭션으로 처리
- 중간 상태 없이 모든 작업이 한 번에 성공하거나 실패

### Optimistic Lock 구현

- WATCH 명령어로 낙관적 락 구현
- 다른 클라이언트가 키를 수정하면 트랜잭션 실패
<img width="1553" alt="스크린샷 2024-10-23 오전 1 34 13" src="https://github.com/user-attachments/assets/bc985417-e999-49a9-81e6-d3e90f3c6902">

- Running Queue 크기가 정확히 10명으로 제한됨
- 동시성 문제 해결
- 대기열 시스템의 안정성 확보
- Redis의 단일 명령어는 원자적이지만, 여러 명령어를 조합할 때는 트랜잭션 처리가 필요함
- 낙관적 락(Optimistic Lock)을 활용한 처리가 대규모 동시성 처리에 효과적이다.
