
### 문제
<img width="701" alt="Image" src="https://github.com/user-attachments/assets/e7a56fde-87a1-4e76-81c3-89d7effca65e" /><br>
- **클라이언트 → Gateway → 서비스** 흐름에서는 `AuthorizationHeaderFilter`를 통해 JWT를 파싱해서 `X-User-Id`, `X-User-Name`, `X-User-Role`을 인증 헤더로 붙일 수 있음.
- 그러나 **FeignClient 내부 요청**에서는 `Authorization` 헤더가 포함되지 않아서 user-service의 SecurityFilter에서 `username`, `role`을 얻어오지 못하는 문제 발생

### 원인
- user-service의 SecurityFilter에서 JWT를 파싱하지 못함 → username/role = null → 인증 실패
- Gateway에서 붙여준 `X-User-Id`, `X-User-Name`, `X-User-Role` 등의 인증 관련 헤더가 Feign 요청에는 자동으로 전달되지 않음
- FeignClient를 통해 다른 서비스를 호출하는 것은 Gateway와는 무관한 Spring 내부 로직 기반의 HTTP 호출이기 때문에 Gateway가 붙여주는 `Authorization` 헤더는 FeignClient 요청에 자동으로 붙지 않는 것이 원인이라고 생각함

### 해결

- FeignClient 내부 요청에 `Authorization`과 `X-User-*` 헤더를 수동으로 전달하도록 공통 모듈에 **AOP + Interceptor** 구현
1. Authorization 저장용 AOP 추가
    - 컨트롤러 진입할 때 Authorization 헤더를 ThreadLocal에 저장해주는 AOP를 공통 모듈에 추가함
2. Feign 요청 시 Authorization + X-User- 헤더 수동 전달
    - Feign 요청할 때 AuthorizationContextHolder에서 토큰을 꺼내서 붙임
    - 추가로 HttpServletRequest에서 X-User-Id, X-User-Name, X-User-Role도 복사해서 함께 붙이도록 함
3. ThreadLocal에 토큰이 없을 경우 요청에서 직접 Authorization 헤더를 읽어와서 안정성 확보
<img src="https://github.com/user-attachments/assets/0eaab980-b915-4a6b-811d-1a7ad52ef908" width="700"/><br>
