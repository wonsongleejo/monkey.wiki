1. Redis 캐싱
- 도입 이유: 데이터베이스 부하를 줄이고, 시스템 전체의 응답 속도를 개선
- 테스트 결과
  ![Image](https://github.com/user-attachments/assets/3c327826-337a-4bb3-8320-18ca2a032925)
  ![Image](https://github.com/user-attachments/assets/551fdeb8-8f3d-423c-a8be-7ec0a145ae89)
  - 응답 속도는 평균 4122ms → 1412ms로 대폭 개선
  - 처리량은 약 3배 상승
- 결론
    - DB 직접 조회 없이 단순 캐싱만으로도 성능 개선 효과가 뚜렷했으며, 시스템 부하가 크게 감소
    - 하지만 아직 정원 초과를 제어할 수 있는 락 처리가 없기 때문에 추가적으로 데이터 무결성 보완을 필요로 함

----


2. **분산 락 - 팝업스토어 예약 **
- 도입 이유 : 다수의 동시 요청으로 인한 정원 초과를 방지하고 데이터 일관성을 보장하기 위해
- 테스트 과정
  - Redis 캐싱만 적용
    ![Image](https://github.com/user-attachments/assets/7a0bbdf2-184c-427f-9433-9d8c353ae3b4)
  - 모든 예약 요청에 분산 락 적용
    ![Image](https://github.com/user-attachments/assets/9a137d0d-1af7-44ad-bf6d-e8b7d461cf11)
  - 정원 임박 시에만 분산 락 적용
    ![Image](https://github.com/user-attachments/assets/e779c851-fcc8-45cc-9721-73d2e118711a)
- 테스트 결과
    - 모든 요청에 Lock을 거는 방식(V3)은 동시성은 안전하지만 성능이 크게 저하
    - 정원 임박 시에만 Lock을 거는 방식(V4)은 동시성 안전성과 성능을 모두 어느 정도 확보 가능.
- 결론 : 정원 임박 시 락 적용한 방식이 실서비스 환경에 더 적합할 것으로 판단
  
---

3. 비관적 락 - 상품 예약
- 도입 이유 : 상품 예약 시, 데이터 정합성 문제가 발생하여 해결하고자 함
    - 상세 내용
        1. JMeter로 number of threads: 100, ramp-up period: 1초, loop count: 10 설정
        2. 상품 예약 시, 기존 재고 5000개에서 DB에 **4,623개** 결과 발생
- 테스트 과정
    - Repository에 Lock 설정
      ```java
      @Lock(LockModeType.PESSIMISTIC_WRITE)
      @Query(value = "select p from ProductEntity p where p.productId = :productId and p.isDeleted = false")
      Optional<ProductEntity> findByProductIdAndIsDeletedFalse(@Param("productId") UUID productId);
- 결과 : 상품 DB 및 Redis에 재고 0으로 정상적으로 재고 감소가 된 것을 확인함      ```