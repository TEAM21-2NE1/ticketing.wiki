## ✅ 문제상황

- 좌석 데이터를 생성후 db에 insert 를 하는 상황
- insert query가 개별로 요청됨 ( ex 좌석 10만개  → insert query 10만번 요청)
- 개별 요청으로 인해 db에 과도한 부하와 잦은 db 통신
- ex) 10만건 insert 응답시간  약 77000ms
    
    ![스크린샷 2024-10-10 시간: 13.23.00.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/83c75a39-3aba-4ba4-a792-7aefe4b07895/bcb792f0-fb93-45bf-a7f4-9ca1a5b84657/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-10-10_%E1%84%89%E1%85%B5%E1%84%80%E1%85%A1%E1%86%AB_13.23.00.png)
    

## 🔑 해결방안

1. jpa batch 설정을 통해 db 통신 횟수를 줄임
    - jpa batch 설정
        
        ``` yaml
        spring:
          jpa:
            properties:
              hibernate:
                jdbc:
                  batch_size: 1000
        ```
        
    - 응답시간 77000ms → 9300ms  약 88% 속도 개선
        ![스크린샷 2024-10-10 시간_ 13 20 07](https://github.com/user-attachments/assets/7f77d63f-accc-4150-9116-a86570676ad0)
        
    - console log 확인 결과 여전히  insert query 개별로 요청
        - jpa batch 는 query 를 멀티벨류로 요청하는것이 아니라 batch size 만큼 모아서 한번의 통신으로 요청하는 방식
        - ex) 10만건 batch size 1000 → 1000개의 insert query 를 100번 요청 함
        - 개별 요청한것 처럼 보이지만 응답속도가 개선된 이유
    - postgres db log 확인결과 - 개별 insert query 로 처리
        
        ![스크린샷 2024-10-10 시간_ 11 54 06](https://github.com/user-attachments/assets/1341fd33-4ada-4cfa-9d85-67510628e666)
        
2. jdbc batchUpdate 를 이용해 insert를 멀티벨류로 한번에 요청
    - jdbc batchUpdate code
        
        ```java
         public void saveAll(List<Seat> seats) {
                String sql = "INSERT INTO p_seat (...) " +
                        "VALUES (...)";
        
                List<Object[]> batchArgs = seats.stream()
                        .map(seat -> new Object[] {
                               ...
                        })
                        .toList();
        
                jdbcTemplate.batchUpdate(sql, batchArgs);
            }
        ```
        
    - 응답시간 77000ms → 3000ms  약 96% 속도 개선
        
        ![스크린샷 2024-10-10 시간_ 13 20 32](https://github.com/user-attachments/assets/4453a5be-1b8a-4bf4-b37f-007e07c408a0)
        
    - insert query 도 한번만 요청 하는것을 확인
    - 하지만 postgres db log 확인결과 - 개별 insert query 로 처리
3. postgres reWriteBatchedInserts=true 설정으로 db 멀티벨류 쿼리로 처리
    - reWriteBatchedInserts=true 설정
        
        ```yaml
         datasource:
            url: jdbc:postgresql://${url}/performance?reWriteBatchedInserts=true
            username: ${username}
            password: ${password}
        ```
        
    - 응답시간 77000ms → 1600ms 약 98% 속도 개선
        ![스크린샷 2024-10-10 시간_ 14 25 32](https://github.com/user-attachments/assets/3f596880-561a-48c1-81e2-369318814fc1)
        
    - postgres db log 확인 결과 멀티벨류 쿼리로 재작성후 처리
        - 1920개씩 파라미터를 받아서 멀티벨류 insert query 작성 후 처리
        - 요청한 데이터의 컬럼 15개 → 128개의 데이터를 한번에 insert 요청
     
        ![스크린샷 2024-10-21 시간_ 21 11 33](https://github.com/user-attachments/assets/86408974-c5fb-4b6a-948c-2120101e4e9f)
        

### ✨ 주의사항:

- jdbc batchUpdate 는 데이터를 메모리에 저장 후 한번에 db에 요청 하는 것이기 때문에  Out of Memory 예외가 터질수 있음
- 실제 서비스에 적용한다면 모니터링을 통해 메모리 부족을 확인하고 batch size를 조절 할 필요가 있음
- 우리 서비스의 경우 공연좌석정보를 공공데이터 api에서 확인결과 10만건이 넘는 공연장은 1곳밖에 없어 한번에 10만건 정도의 데이터를 요청 할 일이 적음
- 10만건의 데이터양이 20MB 정도라서 과도한 트래픽이 몰리는 상황이 아니라면 OOM 예외가 생기지 않을 것이라 판단 jdbc batchUpdate를 사이즈 제약없이 적용