- 도입 이유
    - 비동기 처리를 통해 예약 생성 트랜잭션을 빠르게 끝내고 서비스 응답 속도를 향상시킬 수 있다.
    - 예약 생성 이후의 후속 작업(예: Slack 알림, 통계 집계 등)을 느슨하게 연결해 시스템 확장성과 유연성을 높일 수 있다.
- Excalidraw를 통한 Kafka 논의 과정
  ![Image](https://github.com/user-attachments/assets/65466c3e-6e81-4e00-9582-1482a1fc3812)