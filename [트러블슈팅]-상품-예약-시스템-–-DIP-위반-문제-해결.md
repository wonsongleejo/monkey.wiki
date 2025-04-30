### **문제**

- ProductReservationValidatorV2가 Redis구현체에 직접 의존하여 DIP 위반
- Redis 캐싱 로직이 Validator와 Service에 중복되어 유지보수 어려움

### **원인 분석**

- 상위 계층(Validator)이 하위 인프라 계층(Redis)에 직접 의존
- Redis 관련 로직이 여러 클래스에 분산, 코드 중복 심화

### **해결**

- 재고 관리용 인터페이스 ProductStockService 도입
- Redis 연동은 ProductStockRedisService로 구현하고, Validator는 인터페이스에만 의존하도록 변경
- 캐싱 로직을 단일 서비스로 통합하여 관심사 분리

<table>
  <tr>
    <th>해결 전</th>
    <th>해결 후</th>
  </tr>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/91ec52cc-814c-4bdc-a363-df5a9a159214" width="700"/></td>
    <td><img src="https://github.com/user-attachments/assets/f2c380fa-057d-469e-a073-59832cf35621" width="700"/></td>
  </tr>
</table>
