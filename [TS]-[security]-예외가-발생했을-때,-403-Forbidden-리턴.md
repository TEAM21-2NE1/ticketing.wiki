## ✅ 문제 상황
- 입력값을 잘 못 보냈을 때, 400대가 아닌 500 에러 발생

- 입력값이 잘못되었을 때, 400번대 에러가 발생해야 하지만 500번대 에러가 발생하는 문제가 있었습니다. 일반적으로 스프링 부트에서는 예외 처리가 제대로 이루어지지 않으면 500번대 에러가 발생합니다. 그런데 Spring Security를 적용한 환경에서는 메소드에서 예외가 발생했을 때 403 Forbidden 에러가 종종 발생하는 경우가 있습니다. 심지어 존재하지 않는 URL에 접속해 404 Not Found가 발생해야 할 상황에서도 403 Forbidden이 발생했습니다.

## 🧐 원인 분석

스프링 부트는 기본적으로 예외가 발생하면 `/error` URI로 매핑을 시도합니다. 이때 서비스 로직에서 발생한 예외가 제대로 처리되지 않으면, 예외가 전파되어 결국 `/error` 경로로 이동하게 됩니다. 그러나 이 경로도 Spring Security의 필터 체인을 거치면서 권한 검사를 받습니다. 만약 `/error` 경로에 대한 접근 권한이 명시적으로 허용되지 않았다면, Spring Security는 해당 요청을 권한이 없는 접근으로 간주해 403 Forbidden 오류를 반환하게 됩니다. 즉, 에러 발생 시 권한 검증이 이루어져 403 오류가 발생하는 것이 문제의 원인입니다.

## 🔑 해결 방안

이 문제를 해결하기 위해 두 가지 방법을 적용하였습니다.

1. **GlobalExceptionHandler에서 예외 처리 보완**
우선, 서비스 로직에서 발생하는 예외를 GlobalExceptionHandler에서 처리하여, 500번대 에러가 아닌 적절한 400번대 에러가 반환되도록 보완했습니다. 특히, 입력값이 잘못된 경우에는 `MethodArgumentNotValidException`, `HttpMessageNotReadableException`과 같은 예외를 잡아 400 Bad Request 응답을 반환하도록 했습니다.
    
    ```java
    @ControllerAdvice
    public class GlobalExceptionHandler {
    
        @ExceptionHandler(MethodArgumentNotValidException.class)
        public ResponseEntity<Object> handleValidationException(MethodArgumentNotValidException ex) {
            // 잘못된 요청에 대해 400 Bad Request 응답 반환
            return new ResponseEntity<>("잘못된 입력입니다.", HttpStatus.BAD_REQUEST);
        }
    
        @ExceptionHandler(HttpMessageNotReadableException.class)
        public ResponseEntity<Object> handleJsonParseException(HttpMessageNotReadableException ex) {
            // JSON 형식의 입력 오류 처리
            return new ResponseEntity<>("입력 형식이 올바르지 않습니다.", HttpStatus.BAD_REQUEST);
        }
    
        // 그 외 예외 처리
    }
    ```
    
    이렇게 적절한 예외 처리를 추가함으로써, 예상치 못한 500 Internal Server Error가 발생하는 상황을 줄일 수 있었습니다.
    
2. **Spring Security에서 `/error` 경로에 대한 권한 검증 제외**
그럼에도 불구하고 처리되지 않은 예외가 발생하여 `/error` 경로로 이동하게 될 경우, Spring Security에서 권한 검증이 이루어지지 않도록 설정을 추가했습니다. Spring Security의 `HttpSecurity` 설정에서 `/error` 경로는 권한 검증 없이 접근할 수 있도록 허용하였습니다.
    
    ```java
    http
        .authorizeExchange(exchanges -> exchanges
            .pathMatchers("/error").permitAll() // /error 경로에 대해 권한 검증 없이 접근 허용
            .anyExchange().authenticated()
        )
        .securityContextRepository(jwtAuthenticationFilter);
    ```
    
    이를 통해, 예외 발생 시 `/error` 경로로 매핑되더라도 권한 검증을 통과하지 못해 403 Forbidden 오류가 발생하는 문제를 해결할 수 있었습니다.
    

## ✨결론

이와 같이, GlobalExceptionHandler에서의 예외 처리를 보완하고 Spring Security 설정에서 `/error` 경로에 대한 권한 검증을 제외함으로써, 입력값 오류나 존재하지 않는 URL로 접근할 때 403 Forbidden 대신 적절한 400 Bad Request 또는 404 Not Found 응답이 반환되도록 문제를 해결했습니다.