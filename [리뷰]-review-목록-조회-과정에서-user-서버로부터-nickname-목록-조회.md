→ review 1건 당 1번의 네트워크 통신이 필요 

- **Materialized View를 이용한 CQRS 패턴 설계**
    1. 읽기 전용 요청 처리에 최적화
    2. 시스템 복잡성 증가, 관리 지점 증가 등의 단점 존재
- **review 서버와 user 서버에 중복 nickname 허용**
    1. review 서버에서 nickname 조회하면 되므로 네트워크 비용이 줄어듦
    2. user 서버의 nickname이 변경될 때 마다 review  서버의 nickname도 변경해줘야 하므로 DB IO 비용 증가 예상 
- **bulk 통신을 이용하여 구현**
    1. 기존의 방법에 비해 상대적으로 네트워크 비용 감소 
    2. 간단한 구현 

→ bulk 통신을 이용하여 구현하기로 결정