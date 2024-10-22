## **✅ 문제 상황**

동시에 10000명의 사용자가 접속할 때, RunningQueue는 10명으로 제한되고 나머지 9990명은 WaitingQueue에 들어가야 하는 상황에서 WaitingQueue의 사용자 수가 예상보다 적게 나타나는 현상이 발생

- `available()` 체크와 `push()` 사이에 race condition 발생
- 여러 스레드가 동시에 `available()` 체크를 통과한 후 `push()`를 시도하면서 일부 사용자가 누락되는 현상 발생

``` java
if (!runningQueue.check(user)) {
    if (runningQueue.available()) {
        runningQueue.push(user);
    } else {
        waitingQueue.register(user);
        var waitingTicket = waitingQueue.getTicket(user);
        return GetSeatsResponseDto.waiting(waitingTicket);
    }
}
```

![image (5)](https://github.com/user-attachments/assets/56fe054d-f28d-4317-a7d4-a4d11c5d1fd3)

### **🔑 해결 방안**

- `available()` 체크를 제거하고 바로 `push()`를 시도
- 실패 시 예외 처리를 통해 대기열로 이동
- 이를 통해 큐 상태 체크와 등록 사이의 race condition 제거
- WaitingQueue 사용자 수가 정확히 예상값(9990명)과 일치
- 동시성 처리의 안정성 향상
- 사용자 누락 현상 제거
``` java
if (!runningQueue.check(user)) {
    try {
        runningQueue.push(user);
    } catch (OrderException e) {
        waitingQueue.register(user);
        var waitingTicket = waitingQueue.getTicket(user);
        return GetSeatsResponseDto.waiting(waitingTicket);
    }
}
```

![image (6)](https://github.com/user-attachments/assets/6e343f76-b272-4993-9c4f-17593df994c2)


