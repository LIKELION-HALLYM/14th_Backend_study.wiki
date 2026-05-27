# JWT (JSON Web Token)
 
JWT는 클라이언트와 서버 간 인증 정보를 토큰 형태로 주고받는 방식이다. 스프링 시큐리티는 세션 기반 인증, JWT는 토큰 기반 인증이다.
 
---
 
## Background
 
- HTTP는 정보를 유지하지 않는 stateless한 특성을 가져, 각 통신의 상태가 저장되지 않기 때문에 웹사이트에서는 인증을 관리하기 위한 방법이 필요하다.
- **stateless** : 무상태, 즉 클라이언트와 서버 관계에서 서버가 클라이언트의 상태를 보존하지 않음을 의미함.
- **인증(Authentication)** : 유저가 누구인지 확인하는 절차 (예) 로그인 / 회원가입
- **인가(Authorization)** : 유저의 요청에 대한 권한을 확인하고 허가해주는 것
- **JWT(JSON Web Token)** : 클라이언트가 서버로부터 발급받은 토큰을 매 요청 시 헤더에 담아 보내는 방식. 서버는 세션을 저장하지 않아도 토큰 자체로 인증을 검증할 수 있다.
---
 
## JWT 구조
 
JWT는 `.`으로 구분된 3가지 파트로 구성된다.
 
```
xxxxx.yyyyy.zzzzz
Header.Payload.Signature
```
 
| 파트 | 설명 |
|---|---|
| **Header** | 토큰 타입(JWT), 서명 알고리즘(HS256 등) |
| **Payload** | 사용자 정보 (id, email, role 등) - 암호화되지 않음 |
| **Signature** | Header + Payload를 Secret Key로 서명한 값 - 위변조 방지 |
 
> Payload는 Base64로 인코딩되어 있을 뿐, 누구나 디코딩 가능하다. 민감한 정보는 담지 않는다.
 
---
 
## JWT가 적용된 로그인 동작 원리
 
### 로그인 요청 흐름
 
```
1. [사용자] POST /api/users/login (email, password)
        ↓
2. JwtAuthFilter (OncePerRequestFilter)
   - /login 경로는 필터 통과 (permitAll)
        ↓
3. UserService.login()
   - UserRepository에서 email로 UserEntity 조회
   - BCrypt matches()로 비밀번호 검증
        ↓
4. JwtTokenProvider.createToken()
   - userId, email을 Payload에 담아 JWT 생성
   - Secret Key로 서명
        ↓
5. [서버 → 클라이언트] 응답 바디에 JWT 토큰 반환
```
 
### 인증이 필요한 요청 흐름
 
```
1. [사용자] GET /api/posts (Authorization: Bearer {token})
        ↓
2. JwtAuthFilter (OncePerRequestFilter)
   - Authorization 헤더에서 토큰 추출
   - JwtTokenProvider.validateToken()으로 유효성 검증
   - 토큰에서 userId 추출
   - UsernamePasswordAuthenticationToken 생성
   - SecurityContextHolder에 저장
        ↓
3. Controller → Service → Repository 정상 처리
```
 
---
 
## SecurityConfig 클래스
 
세션을 사용하지 않도록 `STATELESS`로 설정하고, JWT 필터를 등록한다.
 
```java
@Configuration
@RequiredArgsConstructor
public class SecurityConfig {
 
    private final JwtTokenProvider jwtTokenProvider;
 
    @Bean
    public BCryptPasswordEncoder bCryptPasswordEncoder() {
        return new BCryptPasswordEncoder();
    }
 
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        return http
                .csrf(AbstractHttpConfigurer::disable)
                .formLogin(AbstractHttpConfigurer::disable)
                .httpBasic(AbstractHttpConfigurer::disable)
                .sessionManagement(session -> session
                        .sessionCreationPolicy(SessionCreationPolicy.STATELESS)) // 세션 미사용
                .authorizeHttpRequests(auth -> auth
                        .requestMatchers("/api/users/login", "/api/users/signup").permitAll()
                        .anyRequest().authenticated())
                .addFilterBefore(new JwtAuthFilter(jwtTokenProvider),
                        UsernamePasswordAuthenticationFilter.class) // JWT 필터 등록
                .build();
    }
}
```
 
- `STATELESS` : 서버가 세션을 생성하지 않음. 매 요청마다 토큰으로 인증
- `addFilterBefore` : `UsernamePasswordAuthenticationFilter` 앞에 JWT 필터 삽입
---
 
## application.properties 설정
 
JWT Secret Key와 만료 시간을 설정한다.
 
```properties
# JWT
jwt.secret=thisIsASecretKeyForJwtTokenGenerationMustBe256BitsLong!!
jwt.expiration=86400000
```
 
- `jwt.secret` : 토큰 서명에 사용하는 비밀 키 (256bit 이상)
- `jwt.expiration` : 토큰 만료 시간 (ms 단위, 86400000 = 24시간)
---
 
## 과제 1: user 엔티티 구현
 
### 필드
 
| 필드명 | 타입 | 설명 |
|---|---|---|
| id | Long | 사용자 고유 ID |
| email | String | 사용자 이메일, 로그인 ID로 사용 |
| password | String | 암호화된 비밀번호 |
 
### 조건
 
- `id`는 기본키로 설정
- `email`은 중복될 수 없도록 설정
---
 
## 과제 2: 회원가입 API 구현
 
### 요구사항
 
- 사용자는 이메일과 비밀번호를 입력하여 회원가입
- 이미 가입된 이메일로는 회원가입을 할 수 없음 (예외처리)
- 비밀번호는 암호화하여 저장
### 요청
 
- HTTP Method: `POST`
- 회원가입: `/api/users/signup`
### 요청 데이터
 
```json
{
  "email": "test@example.com",
  "password": "1234"
}
```
 
### 응답 데이터
 
```json
{
  "id": 1,
  "email": "test@example.com",
  "token": "eyJhbGciOiJIUzM4NCJ9..."
}
```
 
### 예외처리
 
| 상황 | 처리 |
|---|---|
| 이메일이 비어있는 경우 | 400 Bad Request |
| 비밀번호가 비어있는 경우 | 400 Bad Request |
| 이미 가입된 이메일인 경우 | 409 Conflict |
 
---
 
## 과제 3: 로그인 API 구현
 
### 요구사항
 
- 사용자는 이메일과 비밀번호를 입력하여 로그인
- 가입되지 않은 이메일로 로그인할 수 없음
- 비밀번호가 일치하지 않으면 로그인할 수 없음
- 로그인 성공 시 JWT 토큰 반환
### 요청
 
```http
POST /api/users/login
```
 
### 요청 데이터
 
```json
{
  "email": "test@example.com",
  "password": "1234"
}
```
 
### 응답 데이터
 
```json
{
  "id": 1,
  "email": "test@example.com",
  "token": "eyJhbGciOiJIUzM4NCJ9..."
}
```
 
### 예외처리
 
| 상황 | 처리 |
|---|---|
| 이메일이 비어있는 경우 | 400 Bad Request |
| 비밀번호가 비어있는 경우 | 400 Bad Request |
| 가입되지 않은 이메일인 경우 | 404 Not Found |
| 비밀번호가 일치하지 않는 경우 | 401 Unauthorized |
 
---
 
## 과제 4: JwtTokenProvider 구현
 
JWT 토큰 생성 및 검증을 담당하는 클래스
 
### 구현 메서드
 
| 메서드 | 설명 |
|---|---|
| `createToken(Long userId, String email)` | JWT 토큰 생성 |
| `validateToken(String token)` | 토큰 유효성 검증 |
| `getUserIdFromToken(String token)` | 토큰에서 userId 추출 |
 
---
 
## 과제 5: JwtAuthFilter 구현
 
매 요청마다 JWT 토큰을 검증하는 필터
 
### 동작 순서
 
1. `Authorization` 헤더에서 `Bearer {token}` 추출
2. `JwtTokenProvider.validateToken()`으로 유효성 검증
3. 유효하면 `SecurityContextHolder`에 인증 정보 저장
4. 유효하지 않으면 다음 필터로 통과 (컨트롤러에서 403 처리)