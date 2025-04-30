### 문제

- 다수의 유저가 동시에 동일 상품을 예약할 경우 한정된 재고를 초과하여 예약 성공할 가능성이 있었음
- 단순 재고 체크 후 예약을 완료하는 로직에서는 데이터 정합성 보장이 어려움
- 동시성 제어가 필요한 상황

### 해결

- 공통모듈에 Redisson 기반 분산 락 적용을 위한 기능 추가
    - `@DistributedLock` 커스텀 어노테이션 정의
    - DistributedLockAspect AOP 클래스 구현
    - RedissonConfig 설정 클래스 추가
- 상품 예약 메서드에 `@DistributedLock` 적용
    - 상품 단위로 락을 획득하여 요청 순차 처리
    - 동시에 여러 명이 동일 상품을 예약해도 정확히 재고 수량만큼만 성공하도록 함

### 결과
- 재고가 5개인 상품에 대해 40명의 유저가 동시에 요청을 보내는 테스트 진행

  - 분산 락 적용 전: 40개의 요청 중 24건 예약 성공 ⇒ 상품 재고 초과
    <img width="800" alt="Image" src="https://github.com/user-attachments/assets/170b50fb-509e-4572-a83d-e04caae1a303" />
    <img width="800" alt="Image" src="https://github.com/user-attachments/assets/c500f3a2-94b2-4131-9022-1053780c31dd" /><br>
    
  - 분산 락 적용 후: 40개의 요청 중 5건 예약 성공
    - 락 적용으로 평균 응답 속도는 약간 증가했지만 데이터 정합성이 확실히 보장된다는 점에서 충분히 감수할 수 있는 수준이라고 판단함<br>
    <img width="800" alt="Image" src="https://github.com/user-attachments/assets/6848c0b5-013f-4e35-ac25-7acda237766c" />
    <img width="800" alt="Image" src="https://github.com/user-attachments/assets/55af57ed-b233-4088-890b-6ccd0dbb4259" /><br>
