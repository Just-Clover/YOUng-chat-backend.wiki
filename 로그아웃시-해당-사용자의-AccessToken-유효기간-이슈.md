## 1. 문제 상황
- 서비스를 사용하는 사용자가 로그아웃을 하였을 때, 해당 AccessToken의 유효기간이 남아있어 
서버측에서 유효한 Token으로 인식하는 문제 발생

## 2. 발생 원인 분석
- JWT 인증 방식은 Session 인증 방식과 달리 서버에서 관리하지 않으므로 이를 서버측에서 처리 불가능

## 3. 문제 해결 
- Redis의 TTL의 기능을 이용해 해당 만료 기간 - 현재 시간을 계산하여 Redis 서버에 저장해 이를 관리하게 구성
- 로그아웃을 한 사용자의 AccessToken은 BlackList로 저장
- 서버의 인가 필터 단에서 Blacklist에 등록되어 있는 AccessToken 인지 검증하여 문제 해결

```java 
// JwtUtil
public long getExpirationSecondsFromToken(String token) {
        Claims claims = Jwts.parserBuilder()
            .setSigningKey(key)
            .build()
            .parseClaimsJws(token)
            .getBody();

        long expirationMillis = claims.getExpiration().getTime();
        long currentMillis = System.currentTimeMillis();

        return (expirationMillis - currentMillis) / MILLISECONDS_TO_SECONDS; //TTL은 초단위이므로 초단위로 변경
    }

```

```java
@Component
@RequiredArgsConstructor
public class LogoutHandlerImpl implements LogoutHandler {

    private final RedisUtil redisUtil;
    private final JwtUtil jwtUtil;
    private final BlacklistService blacklistService;

    @Override
    public void logout(final HttpServletRequest request, final HttpServletResponse response,
        final Authentication authentication) {
        String refreshToken = jwtUtil.getTokenFromHeader(request, REFRESH_TOKEN_HEADER);
        String accessToken = jwtUtil.getTokenFromHeader(request, ACCESS_TOKEN_HEADER);

        // Redis에 저장되어있는 refreshToken 삭제
        if (StringUtils.hasText(refreshToken)) {
            redisUtil.delete(refreshToken);
        }

        // AccessToken의 남은 만료시간만큼 만료시간을 설정
        long expiration = jwtUtil.getExpirationSecondsFromToken(accessToken);
        
        // 남은 만료시간만큼 TTL을 설정해 블랙리스트에 저장
        blacklistService.addTokenToBlacklist(accessToken, expiration);
    }
}
```
```java
@RequiredArgsConstructor
public class JwtAuthorizationFilter extends OncePerRequestFilter {
    .
    .
    if (blacklistService.isTokenBlackListed(accessToken)) {
        throw new GlobalException(ACCESS_DENY);
    }
    (생략)
}
```